# Runbook de Deploy e Operação — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## Pré-requisitos

| Componente | Versão mínima | Estado |
|-----------|--------------|--------|
| Docker | 24.x | Obrigatório |
| Docker Compose | 2.x | Obrigatório |
| VPS Linux | Ubuntu 22.04+ | Recomendado |
| Domínio com HTTPS | — | Obrigatório (webhooks requerem HTTPS) |
| n8n | 1.x self-hosted | Obrigatório |
| Evolution API | 2.x | Obrigatório |
| Supabase projeto | — | Obrigatório |

---

## Deploy inicial (do zero)

### 1. Clonar e configurar variáveis

```bash
git clone https://github.com/RobsonAdvincula/whatsapp-ai-agent-n8n.git
cd whatsapp-ai-agent-n8n
cp .env.example .env
nano .env  # preencher todas as variáveis — ver secção abaixo
```

### 2. Variáveis de ambiente obrigatórias

```env
EVOLUTION_API_URL=https://evolution.seudominio.com
EVOLUTION_API_KEY=chave-gerada-aleatoriamente-32-chars
WHATSAPP_INSTANCE=nome-da-instancia
OPENAI_API_KEY=sk-proj-...
SUPABASE_URL=https://xyzabc.supabase.co
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiJ9...
HUMAN_HANDOFF_EMAIL=equipa@seudominio.com
HUMAN_HANDOFF_SLACK_WEBHOOK=https://hooks.slack.com/services/...
CONFIDENCE_THRESHOLD=0.75
SESSION_TIMEOUT_HOURS=24
MAX_MESSAGES_PER_SESSION=50
```

### 3. Supabase — executar schema

```bash
# Usando psql
psql -h db.xyzabc.supabase.co -U postgres -d postgres -f docs/schema.sql

# Ou via Supabase Studio → SQL Editor → colar conteúdo de docs/schema.sql
```

### 4. Docker Compose — subir serviços

```bash
docker-compose up -d

# Verificar que os serviços estão a correr
docker-compose ps
```

```yaml
# docker-compose.yml (referência)
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - N8N_HOST=n8n.seudominio.com
      - N8N_PROTOCOL=https
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

  evolution:
    image: atendai/evolution-api:latest
    ports:
      - "8080:8080"
    environment:
      - AUTHENTICATION_TYPE=apikey
      - AUTHENTICATION_API_KEY=${EVOLUTION_API_KEY}
    volumes:
      - evolution_data:/evolution/instances
    restart: unless-stopped

volumes:
  n8n_data:
  evolution_data:
```

### 5. Importar workflow no n8n

1. Abrir `https://n8n.seudominio.com`
2. Login com credenciais do `N8N_BASIC_AUTH_*`
3. Menu → Workflows → Import from File
4. Seleccionar `workflow/whatsapp-ai-agent.json`
5. Configurar credenciais: OpenAI, Evolution API, Supabase, Slack
6. **NÃO activar ainda** — testar primeiro

### 6. Configurar Evolution API e ligar WhatsApp

```bash
# Criar instância
curl -X POST https://evolution.seudominio.com/instance/create \
  -H "apikey: ${EVOLUTION_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"instanceName": "nome-da-instancia", "token": "token-da-instancia"}'

# Obter QR code para ligação WhatsApp
curl https://evolution.seudominio.com/instance/connect/nome-da-instancia \
  -H "apikey: ${EVOLUTION_API_KEY}"
# Resposta inclui QR code → ler com WhatsApp no telemóvel
```

### 7. Configurar webhook da Evolution API para o n8n

```bash
curl -X POST https://evolution.seudominio.com/webhook/set/nome-da-instancia \
  -H "apikey: ${EVOLUTION_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://n8n.seudominio.com/webhook/whatsapp-incoming",
    "webhook_by_events": false,
    "webhook_base64": false,
    "events": ["MESSAGES_UPSERT"]
  }'
```

### 8. Teste de ponta a ponta

```bash
# 1. Activar workflow no n8n (toggle ON)
# 2. Enviar mensagem de teste para o número WhatsApp
# 3. Verificar no n8n: Executions → deve aparecer 1 execução recente
# 4. Verificar no Supabase: SELECT * FROM sessions LIMIT 1;
# 5. Verificar resposta recebida no WhatsApp
```

---

## Operação diária

### Verificar estado dos serviços

```bash
docker-compose ps
# Esperado: n8n e evolution com status "Up"

# Verificar logs de erro
docker-compose logs --tail=50 n8n | grep -i error
docker-compose logs --tail=50 evolution | grep -i error
```

### Verificar métricas no Supabase

```sql
-- Sessões das últimas 24h
SELECT status, COUNT(*) FROM sessions
WHERE created_at >= NOW() - INTERVAL '24 hours'
GROUP BY status;

-- Taxa de escalação (7 dias)
SELECT
  COUNT(CASE WHEN status = 'human_active' THEN 1 END)::FLOAT / COUNT(*) * 100 as esc_rate
FROM sessions WHERE created_at >= NOW() - INTERVAL '7 days';
```

### Reiniciar serviços (sem perda de dados)

```bash
docker-compose restart n8n      # só n8n
docker-compose restart evolution # só Evolution API
docker-compose restart          # ambos
```

---

## Troubleshooting

### Webhook não está a receber mensagens

1. Verificar que o workflow está **activo** no n8n (toggle ON)
2. Verificar URL do webhook no n8n: Workflow → Trigger node → URL
3. Testar webhook manualmente:
   ```bash
   curl -X POST https://n8n.seudominio.com/webhook/whatsapp-incoming \
     -H "Content-Type: application/json" \
     -d '{"test": true}'
   ```
4. Verificar se a Evolution API está configurada com o webhook correcto
5. Verificar firewall VPS: porta 5678 acessível de fora

### GPT-4o timeout

Se a OpenAI demorar > 30s:
1. Verificar status em https://status.openai.com
2. Reduzir `max_tokens` no nó OpenAI do n8n
3. Verificar créditos disponíveis na conta OpenAI

### Sessão bloqueada em `human_active`

```sql
-- Fechar sessões humanas abertas há > 2h sem actividade
UPDATE sessions SET status = 'closed'
WHERE status = 'human_active'
  AND updated_at < NOW() - INTERVAL '2 hours';
```

### Erro de Supabase "violates row-level security policy"

Verificar que o n8n está a usar a `service_role` key, não a `anon` key.
