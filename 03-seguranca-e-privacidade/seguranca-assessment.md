# Avaliação de Segurança — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27
**Framework:** Lethal Trifecta (Dados Sensíveis × Acesso Externo × Código Executável)

---

## Lethal Trifecta

| Dimensão | Avaliação | Detalhe |
|----------|-----------|---------|
| **Dados sensíveis** | **ALTO** | PII: nome, telefone, empresa, budget de utilizadores WhatsApp; dados guardados em Supabase |
| **Acesso externo** | **ALTO** | Webhook público da Evolution API; n8n acessível via VPS; OpenAI API externa |
| **Código executável** | **MÉDIO** | Workflow n8n processa inputs de utilizadores finais não autenticados |

**Risco combinado: ALTO** — Sistema em produção com PII e endpoints públicos. Requer controlos robustos.

---

## Dados e PII

### O que é recolhido
| Campo | Fonte | Armazenamento | Retenção |
|-------|-------|---------------|---------|
| Número de telefone | WhatsApp | Supabase `sessions` | 24h TTL (inactivas) |
| Nome | Fluxo de qualificação | Supabase `leads` | Indefinido (ver RGPD) |
| Empresa | Fluxo de qualificação | Supabase `leads` | Indefinido |
| Budget range | Fluxo de qualificação | Supabase `leads` | Indefinido |
| Histórico de conversa | Todas as mensagens | Supabase `messages` | 24h TTL (inactivas) |

### Conformidade RGPD

**Risco:** O sistema recolhe dados pessoais de residentes europeus sem consentimento explícito no momento da recolha.

**Acções obrigatórias:**
1. Adicionar mensagem de boas-vindas com aviso de privacidade e pedido de consentimento antes de recolher dados
2. Implementar mecanismo de eliminação de dados a pedido (`DELETE WHERE phone_number = ?`)
3. Documentar base legal de tratamento (interesse legítimo ou contrato)
4. Nomear responsável pelo tratamento de dados
5. Política de retenção clara: dados de leads activos vs inactivos

---

## Credenciais e segredos

### Inventário de credenciais

| Credencial | Onde usada | Risco se exposta | Mitigação |
|------------|-----------|-----------------|-----------|
| `OPENAI_API_KEY` | n8n → GPT-4o | Custos ilimitados, uso abusivo | n8n Credentials; nunca em .env commitado |
| `EVOLUTION_API_KEY` | n8n → Evolution API | Acesso total à conta WhatsApp | n8n Credentials; rotação mensal |
| `SUPABASE_SERVICE_KEY` | n8n → Supabase | Bypass de RLS, acesso total à DB | n8n Credentials; usar `anon` key quando possível |
| `HUMAN_HANDOFF_SLACK_WEBHOOK` | n8n → Slack | Spam no canal da equipa | n8n Credentials |

**Regra:** NUNCA commitar `.env` com valores reais. O `.env.example` no repositório tem apenas placeholders.

### Verificação anti-leak
Antes de qualquer push:
```bash
grep -rE "(sk-|evol_|eyJ|supabase\.co/rest)" . --include="*.json" --include="*.env" --include="*.md"
```

---

## Segurança do webhook

O webhook da Evolution API está exposto publicamente. Sem validação de origem, qualquer agente pode enviar mensagens falsas.

**Mitigações implementadas:**
- Deduplicação por `message_id` — previne replay attacks
- Rate limiting: máximo de mensagens por sessão em janela de tempo
- Ignorar mensagens de grupos e status updates

**Mitigações recomendadas (pendente):**
- Validar HMAC-SHA256 do payload se suportado pela Evolution API
- IP allowlist do servidor Evolution API no firewall do VPS n8n
- Monitorização de volume anómalo de webhooks

---

## Segurança do VPS

| Controlo | Estado | Detalhe |
|----------|--------|---------|
| SSH com chave RSA | Deve estar activo | Desactivar password auth |
| UFW firewall | Deve estar activo | Portas: 22, 80, 443, 8080 (n8n), Evolution port |
| Docker sem root | Recomendado | Usar rootless Docker ou USER nonroot |
| HTTPS / TLS | Obrigatório | Certbot + nginx como reverse proxy |
| Actualizações automáticas | Recomendado | `unattended-upgrades` em Ubuntu |

---

## Supabase Row-Level Security

RLS activada em todas as tabelas. Política exemplo para `sessions`:

```sql
-- Só o service role pode ler todas as sessões
CREATE POLICY "service_role_all" ON sessions
  FOR ALL USING (auth.role() = 'service_role');

-- Utilizadores anon não têm acesso
-- (n8n usa service role key — RLS bypassed para operações legítimas)
```

Nunca usar a `service_role` key no frontend. O n8n opera server-side, portanto é aceitável.

---

## Checklist de segurança

- [x] Credenciais em n8n Credentials (nunca hardcoded)
- [x] `.env.example` sem valores reais
- [x] Deduplicação de mensagens
- [x] Rate limiting activo
- [x] Supabase RLS activada
- [ ] HMAC validation do webhook Evolution API (pendente)
- [ ] Mensagem de consentimento RGPD (pendente)
- [ ] Mecanismo de eliminação de dados (pendente)
- [ ] IP allowlist no firewall VPS (pendente)
- [ ] Rotação de credenciais documentada (pendente)
