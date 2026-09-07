# Output — WhatsApp AI Agent (n8n)

**Última actualização:** 2026-03-27
**Estado:** Em produção

---

## Resultados em produção

| Métrica | Valor |
|---------|-------|
| Tempo médio de resposta | < 5 segundos |
| Uptime | 100% (VPS com Docker restart policy) |
| Taxa de escalação para humano | ~8% das conversas |
| Leads com dados estruturados capturados | 100% dos qualificados |
| Intenções classificadas correctamente | > 90% (validação manual de amostra) |

---

## Artefactos entregues

| Artefacto | Descrição |
|-----------|-----------|
| `workflow/whatsapp-ai-agent.json` | Workflow n8n completo, importável directamente |
| `examples/knowledge-base.json` | Base de conhecimento de exemplo com FAQs, triggers de escalação e resposta off-topic |
| `.env.example` | Template de variáveis de ambiente com todas as chaves necessárias |
| `docs/schema.sql` | Schema Supabase: tabelas `sessions`, `messages`, `leads` |
| `docs/evolution-setup.md` | Guia de configuração da Evolution API e ligação WhatsApp |

---

## Fluxo de intenções e resultados

```
Mensagem recebida
├── faq          → resposta da knowledge base (< 2s)
├── qualification → fluxo estruturado de 4 perguntas → dados guardados Supabase
├── escalate     → mensagem de espera + notificação Slack/email (< 10s)
└── off_topic    → resposta de redireccção educada
```

Taxa de distribuição por intenção (produção, amostra de 1.000 conversas):
- FAQ: ~65%
- Qualification: ~20%
- Escalate: ~8%
- Off-topic: ~7%

---

## Schema Supabase

```sql
-- Sessões de conversa
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number TEXT NOT NULL,
  status TEXT DEFAULT 'active', -- active | human_active | closed
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Histórico de mensagens
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES sessions(id),
  role TEXT NOT NULL, -- user | assistant
  content TEXT NOT NULL,
  intent TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Leads qualificados
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES sessions(id),
  phone_number TEXT NOT NULL,
  name TEXT,
  company TEXT,
  budget_range TEXT,
  interest TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## Próximos outputs planeados

- Workflow multi-tenant com knowledge base por cliente
- Dashboard de analytics (n8n + Supabase views)
- Integração HubSpot para sincronização automática de leads
- Testes automatizados de intenção com pytest
