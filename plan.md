# Plano — WhatsApp AI Agent (n8n)

**Data de início:** 2026-03-27
**Estado:** Em produção — resposta < 5s, escalação humana ~8%
**Responsável:** Robson Advincula

---

## Objectivo

Disponibilizar um agente de IA para WhatsApp que qualifica leads, integra novos clientes, responde a FAQs 24/7 e passa o controlo a um humano quando necessário — tudo orquestrado via n8n, sem código customizado no caminho crítico.

---

## Contexto

Muitas PMEs perdem leads por falta de resposta rápida fora de horário. Um agente WhatsApp que responde em < 5s, classifica intenção e recolhe dados estruturados elimina esse bottleneck sem contratar mais staff. O handoff para humano garante que conversas complexas ou sensíveis são geridas com cuidado.

---

## Fases

### Fase 1 — Core agent (concluída 2026-03-27)
- [x] Integração Evolution API com n8n via webhook
- [x] Sessão e memória de conversa em Supabase
- [x] Classificação de intenção via GPT-4o (faq/qualification/escalate/off_topic)
- [x] Fluxo de qualificação de leads com recolha estruturada de dados
- [x] HITL: notificação Slack/email + flag `human_active` na sessão
- [x] Rate limiting e deduplicação por WhatsApp message ID

### Fase 2 — Multitenancy e personalização (planeada)
- [ ] Suporte a múltiplos clientes com knowledge bases separadas
- [ ] Interface de configuração (no-code) para editar FAQs e fluxos
- [ ] A/B testing de prompts para optimizar conversão

### Fase 3 — Analytics e optimização (planeada)
- [ ] Dashboard de métricas: taxa de qualificação, tempo médio de conversa, escalações
- [ ] Feedback loop: conversas escaladas usadas para melhorar classificação
- [ ] Integração CRM (HubSpot/Pipedrive) para leads qualificados

---

## Critérios de sucesso

| Métrica | Alvo | Actual |
|---------|------|--------|
| Tempo de resposta | ≤ 5s | **< 5s** ✅ |
| Taxa de escalação humana | ≤ 15% | **~8%** ✅ |
| Leads com dados estruturados | 100% | **100%** ✅ |
| Uptime | ≥ 99% | **100%** ✅ |

---

## Stack técnica

| Componente | Tecnologia |
|-----------|-----------|
| WhatsApp | Evolution API (self-hosted) |
| Orquestração | n8n (self-hosted) |
| LLM | OpenAI GPT-4o |
| Base de dados | Supabase (PostgreSQL + RBAC) |
| Notificações HITL | Slack webhook / email |
| Hosting | Docker + VPS Linux |
