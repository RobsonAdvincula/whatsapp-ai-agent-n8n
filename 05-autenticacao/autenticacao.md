# Autenticação — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## Visão geral

O sistema tem múltiplas camadas de autenticação: acesso ao n8n, acesso ao Supabase, autenticação dos webhooks da Evolution API, e as API keys dos serviços externos (OpenAI, Slack).

---

## n8n — Acesso à interface

### Configuração recomendada

O n8n self-hosted deve ser protegido com:

```bash
# docker-compose.yml
environment:
  - N8N_BASIC_AUTH_ACTIVE=true
  - N8N_BASIC_AUTH_USER=admin
  - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}  # nunca hardcoded
```

**Alternativa mais segura:** n8n com HTTPS + autenticação por OAuth (Google/GitHub) se o n8n estiver num ambiente multi-utilizador.

**Acesso actual:** Só o operador tem acesso. A interface está protegida por HTTPS com autenticação básica.

---

## Supabase — Controlo de acesso

### Chaves disponíveis

| Chave | Uso | Permissões |
|-------|-----|-----------|
| `anon` key | Frontend público | Limitada por RLS |
| `service_role` key | n8n (server-side) | Bypass de RLS — usar com cuidado |

**Regra:** O n8n usa a `service_role` key para operações legítimas (INSERT sessions, SELECT messages, UPDATE leads). Esta chave nunca deve ser exposta em código client-side.

### Row-Level Security

```sql
-- Sessões: só service_role tem acesso total
ALTER TABLE sessions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "service_only" ON sessions
  USING (auth.role() = 'service_role');

-- Messages: idem
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "service_only" ON messages
  USING (auth.role() = 'service_role');

-- Leads: idem
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;
CREATE POLICY "service_only" ON leads
  USING (auth.role() = 'service_role');
```

---

## Evolution API — Autenticação do webhook

### Configuração da instância

```bash
# No servidor Evolution API
AUTHENTICATION_TYPE=apikey
AUTHENTICATION_API_KEY=${EVOLUTION_API_KEY}  # chave gerada aleatoriamente
```

### Validação no n8n

O n8n verifica o header `apikey` em cada webhook recebido:

```javascript
// n8n Function node — validação
const apiKey = $input.first().json.headers['apikey'];
if (apiKey !== $env.EVOLUTION_API_KEY) {
  throw new Error('Unauthorized webhook');
}
```

---

## Gestão de credenciais no n8n

Todas as credenciais são armazenadas nos **n8n Credentials** (encriptados com chave derivada da `N8N_ENCRYPTION_KEY`):

| Credencial n8n | Serviço | Tipo |
|----------------|---------|------|
| OpenAI API | GPT-4o | API Key |
| Evolution API | WhatsApp | API Key + URL |
| Supabase | PostgreSQL | Service Role Key + URL |
| Slack | Notificações HITL | Webhook URL |
| SMTP | Email HITL | User + Password |

**NUNCA** referenciar estas credenciais em nós de código como strings literais. Usar sempre a referência `$credentials.xxx` do n8n.

---

## Rotação de credenciais

| Credencial | Frequência de rotação | Responsável |
|-----------|----------------------|-------------|
| `EVOLUTION_API_KEY` | Mensal | Operador |
| `SUPABASE_SERVICE_KEY` | Trimestral | Operador |
| `OPENAI_API_KEY` | Se comprometida | Operador |
| `N8N_BASIC_AUTH_PASSWORD` | Trimestral | Operador |
| `N8N_ENCRYPTION_KEY` | Nunca (muda sessões) | — |

---

## Autenticação de utilizadores finais (WhatsApp)

Os utilizadores finais **não se autenticam** — qualquer pessoa que envie mensagem para o número WhatsApp pode interagir com o agente. Controlos compensatórios:
- Rate limiting por número de telefone
- Deduplicação por `message_id`
- Ignorar mensagens de grupos e status updates
- HITL para conversas suspeitas (comportamento anómalo)

---

## Checklist de autenticação

- [x] n8n protegido com HTTPS + autenticação básica
- [x] Credenciais em n8n Credentials (encriptadas)
- [x] Supabase RLS activada
- [x] Evolution API com API Key
- [x] Rate limiting por número de telefone
- [ ] HMAC validation do webhook Evolution (pendente)
- [ ] Rotação de credenciais documentada e agendada (pendente)
- [ ] Auditoria de acessos Supabase (pendente — activar pgaudit)
