# Observabilidade — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## Visão geral

O sistema tem três camadas de observabilidade: (1) logs de execução do n8n por nó, (2) métricas de negócio em Supabase (sessões, mensagens, leads, escalações), e (3) disponibilidade do VPS e dos serviços.

---

## Logs do n8n

### Por nó (automático)

O n8n regista o input e output de cada nó em cada execução de workflow. Acesso via:
- UI: Workflow → Executions → clicar numa execução → ver nó a nó
- API: `GET /executions` com filtro por workflow ID e status

### Campos úteis nos logs

```json
{
  "executionId": "12345",
  "workflowId": "whatsapp-ai-agent",
  "startedAt": "2026-03-27T10:30:00Z",
  "stoppedAt": "2026-03-27T10:30:04.2Z",
  "status": "success",
  "data": {
    "intent": "qualification",
    "session_id": "uuid",
    "phone_number": "+351961234567",
    "response_time_ms": 4200
  }
}
```

### Retenção de execuções

No n8n self-hosted, configurar em `Settings → Log Level`:
- Manter execuções com erro: indefinidamente
- Manter execuções com sucesso: 7 dias (evita crescimento ilimitado da DB do n8n)

---

## Métricas de negócio (Supabase)

### Views de monitorização

```sql
-- Sessões por estado (hoje)
CREATE VIEW v_sessions_today AS
SELECT status, COUNT(*) as total
FROM sessions
WHERE created_at >= CURRENT_DATE
GROUP BY status;

-- Intenções por hora (últimas 24h)
CREATE VIEW v_intent_distribution AS
SELECT
  DATE_TRUNC('hour', created_at) as hour,
  intent,
  COUNT(*) as total
FROM messages
WHERE role = 'assistant' AND created_at >= NOW() - INTERVAL '24 hours'
GROUP BY 1, 2
ORDER BY 1 DESC;

-- Leads qualificados hoje
CREATE VIEW v_leads_today AS
SELECT COUNT(*) as leads_qualified, AVG(EXTRACT(EPOCH FROM (updated_at - created_at))) as avg_session_duration_seconds
FROM leads
WHERE created_at >= CURRENT_DATE;

-- Taxa de escalação (últimos 7 dias)
CREATE VIEW v_escalation_rate AS
SELECT
  COUNT(CASE WHEN status = 'human_active' THEN 1 END)::FLOAT / COUNT(*) * 100 as escalation_rate_pct,
  COUNT(*) as total_sessions
FROM sessions
WHERE created_at >= NOW() - INTERVAL '7 days';
```

---

## Alertas de disponibilidade

### UptimeRobot (gratuito)

Configurar monitors para:

| URL | Intervalo | Alerta |
|-----|----------|--------|
| `https://n8n.seudominio.com/health` | 5 min | Email + SMS |
| `https://evolution.seudominio.com/` | 5 min | Email |
| `https://yourproject.supabase.co/rest/v1/` | 5 min | Email |

### Alertas do n8n

No n8n, criar um workflow de monitorização que corra a cada hora:
1. Contar execuções com erro nas últimas 60 min
2. Se > 5 erros → enviar alerta Slack
3. Contar sessões abertas há > 2h (possível sessão bloqueada)
4. Se > 10 → alertar (pode indicar problema no HITL)

---

## Dashboard de métricas (KPIs diários)

Enviar relatório diário automático via n8n workflow (cron 08:00):

```
📊 Relatório WhatsApp Agent — 2026-03-27

Sessões: 48 total | 42 auto-resolvidas | 6 escaladas (12.5%)
Leads qualificados: 9
Tempo médio de resposta: 3.8s
Execuções com erro: 0
Uptime: 100%
```

---

## Detecção de anomalias

| Anomalia | Threshold | Acção |
|---------|----------|-------|
| Taxa de escalação > 20% | Em 1h | Rever prompt do agente |
| Tempo de resposta p95 > 10s | Contínuo | Verificar latência OpenAI |
| Execuções com erro > 5/hora | Contínuo | Alerta Slack imediato |
| Sessões abertas > 48h | Diário | Fechar automaticamente + notificar |
| Zero mensagens em 4h (horário laboral) | Contínuo | Verificar webhook Evolution API |

---

## Rastreabilidade de conversa

Cada mensagem tem `session_id` e `message_id` (do WhatsApp). Para auditar uma conversa específica:

```sql
SELECT m.role, m.content, m.intent, m.created_at
FROM messages m
JOIN sessions s ON s.id = m.session_id
WHERE s.phone_number = '+351961234567'
ORDER BY m.created_at;
```

Útil para debugging de escalações: ver o histórico completo que levou à escalação.
