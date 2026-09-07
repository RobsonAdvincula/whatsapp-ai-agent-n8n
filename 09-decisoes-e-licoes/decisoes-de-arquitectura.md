# Decisões de Arquitectura — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## ADR-001 — n8n como orquestrador (vs código Python/Node.js)
**Data:** 2026-03-27
**Estado:** Aceite

### Contexto
O fluxo de conversação podia ser implementado em código (Python FastAPI, Node.js Express) ou num orquestrador visual (n8n, Zapier, Make).

### Decisão
Usar **n8n self-hosted** como orquestrador.

### Razões
- O cliente pode editar fluxos e FAQs sem depender de um programador após entrega
- Debugging visual: cada nó tem logs separados — muito mais rápido que depurar código
- Credenciais geridas internamente pelo n8n com encriptação
- Self-hosted: sem custos de plataforma, sem limites de execuções, dados não saem do VPS do cliente
- Custo: ~€0/mês (vs Zapier: €50–300/mês para este volume)

### Consequências
- n8n tem limitações para lógica complexa (loops, recursão) — JavaScript nos Code nodes é verbose
- Se o n8n mudar a licença, migração para código próprio é necessária
- Actualizações de versão do n8n precisam de ser geridas manualmente (docker pull)

---

## ADR-002 — Evolution API vs WhatsApp Cloud API oficial
**Data:** 2026-03-27
**Estado:** Aceite (com risco conhecido)

### Contexto
Existem duas formas de integrar WhatsApp: Evolution API (não oficial, simula cliente WhatsApp Business) e WhatsApp Cloud API (oficial, requer verificação de negócio pelo Meta).

### Decisão
Usar **Evolution API** para rapidez de implementação.

### Razões
- Setup em horas vs semanas (Cloud API requer aprovação do Meta que pode demorar 2–4 semanas)
- Sem custo por mensagem (Cloud API cobra €0.03–0.09 por conversa)
- Suporta funcionalidades não disponíveis na API oficial (ex: grupos, status)
- Para PMEs em fase early, o custo zero é decisivo

### Consequências
- **Risco:** O Meta pode detectar e banir o número — este é o risco principal. Mitigado com rate limiting e comportamento humano
- Para clientes de maior escala ou que necessitem de conformidade SLA, migrar para Cloud API
- Documentação de migração deve ser mantida actualizada

---

## ADR-003 — GPT-4o para classificação de intenção (vs modelo próprio treinado)
**Data:** 2026-03-27
**Estado:** Aceite

### Contexto
A classificação de intenção podia ser feita com: (1) regras de keyword matching, (2) modelo de NLP próprio (BERT, FastText), ou (3) LLM via API (GPT-4o, Claude).

### Decisão
Usar **OpenAI GPT-4o** para classificação de intenção e geração de resposta.

### Razões
- Zero custo de treino — não é necessário dataset de conversas rotuladas
- Generaliza automaticamente para variantes de linguagem (PT, EN, girias, erros ortográficos)
- Um único nó OpenAI faz classificação + geração de resposta — simples de manter
- GPT-4o tem latência < 3s para prompts curtos — aceitável

### Consequências
- Custo por conversa: ~€0.01–0.03 (aceitável para volumes até ~10.000 conv/mês)
- Dependência de serviço externo — se a OpenAI tiver downtime, o agente não responde
- Mitigação: fallback para resposta genérica + escalação HITL em caso de timeout
- Para volumes muito altos (> 50.000 conv/mês), avaliar modelo próprio ou modelo local (Llama 3)

---

## ADR-004 — Supabase para persistência (vs Redis, MongoDB, SQLite)
**Data:** 2026-03-27
**Estado:** Aceite

### Contexto
O estado da sessão e o histórico de mensagens precisam de ser persistidos entre webhooks.

### Decisão
Usar **Supabase (PostgreSQL)** como base de dados.

### Razões
- PostgreSQL é relacional — joins entre sessions/messages/leads são naturais
- RLS (Row-Level Security) incorporada — isolamento multi-tenant sem código extra
- REST API automática do Supabase — o n8n pode fazer queries sem configurar ligação PostgreSQL directa
- Free tier suficiente para PMEs (500MB, 2 CPU)
- Supabase Studio para visualização e debugging de dados

### Consequências
- Latência ligeiramente superior a Redis para lookups de sessão (~50ms vs < 5ms)
- Em produção de alta escala, adicionar cache Redis para sessões activas
- O histórico de mensagens cresce indefinidamente — implementar limpeza periódica (TTL 24h para sessões fechadas)

---

## ADR-005 — HITL: notificação Slack/email (vs CRM ou ticketing)
**Data:** 2026-03-27
**Estado:** Aceite

### Contexto
Quando o agente detecta que precisa de um humano, a equipa precisa de ser notificada imediatamente.

### Decisão
Notificação via **Slack webhook** (principal) e **email** (fallback).

### Razões
- Slack tem latência de entrega < 2s e é onde a maioria das equipas já trabalha
- Email como fallback garante que a notificação chega mesmo sem Slack
- Sem integração CRM na Fase 1 — mantém o sistema simples
- O número de telefone na notificação permite ao humano responder directamente no WhatsApp

### Consequências
- O humano responde fora do sistema (directamente pelo WhatsApp) — o histórico não é capturado automaticamente
- Em Q3, integrar CRM (HubSpot) para tracking completo do follow-up
- A sessão fica com `status = human_active` indefinidamente até ser fechada manualmente

---

## Lições aprendidas

### L001 — Deduplicação é obrigatória desde o início
O Evolution API pode enviar o mesmo webhook múltiplas vezes (retry). Sem deduplicação por `message_id`, o agente responde em duplicado — experiência péssima. Implementado desde o primeiro dia.

### L002 — Rate limiting por número, não por IP
Mensagens WhatsApp chegam todas do servidor Evolution API (mesmo IP). O rate limiting deve ser por `phone_number`, não por IP.

### L003 — CONFIDENCE_THRESHOLD de 0.75 é o ponto óptimo
Testamos 0.5 (muitas classificações erradas tratadas como certas) e 0.9 (muitas escalações desnecessárias). 0.75 equilibra autonomia do agente com segurança do HITL. Ajustar conforme o perfil do cliente.

### L004 — O prompt do sistema é o componente mais importante
80% da qualidade das respostas depende do System Prompt do GPT-4o. Deve incluir: persona, restrições de âmbito, instrução de formato de resposta (JSON com campo `intent`), e exemplos de cada intenção.

### L005 — Sessões não fechadas acumulam em `human_active`
Sem TTL, sessões em que o humano nunca "devolveu" ao agente ficam para sempre em `human_active`. Implementar job diário que fecha sessões sem actividade há > 2h.
