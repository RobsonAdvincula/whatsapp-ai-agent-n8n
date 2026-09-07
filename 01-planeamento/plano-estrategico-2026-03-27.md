# Plano Estratégico — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27
**Autor:** Robson Advincula

---

## Visão

Fornecer a PMEs portuguesas e brasileiras um agente WhatsApp de IA que responde, qualifica e integra clientes 24/7, sem código customizado no caminho crítico — 100% operado em n8n para que o cliente possa editar fluxos sem depender de um programador.

---

## Contexto e motivação

O WhatsApp é o canal de comunicação dominante em Portugal e Brasil (> 90% de penetração nos smartphones). PMEs perdem leads porque não conseguem responder fora do horário de expediente. Um agente de IA que responde em < 5s, qualifica com perguntas estruturadas e passa para humano quando necessário elimina esse problema — sem aumentar headcount.

A escolha de n8n como orquestrador (em vez de código Python/Node.js directo) permite ao cliente gerir os fluxos de forma autónoma após entrega, reduzindo dependência do fornecedor.

---

## Objectivos 2026

### Q1 (concluído 2026-03-27)
- [x] Webhook Evolution API → n8n funcional
- [x] Sessão e memória de conversa em Supabase
- [x] Classificação de intenção via GPT-4o
- [x] Fluxo de qualificação de leads (4 perguntas estruturadas)
- [x] HITL: notificação Slack/email, flag `human_active`
- [x] Rate limiting e deduplicação por message ID
- [x] Deploy em VPS com Docker, uptime 100%

### Q2
- [ ] Multitenancy: knowledge base e prompt por cliente
- [ ] Interface no-code para edição de FAQs (Supabase Studio ou form)
- [ ] A/B testing de prompts via feature flag
- [ ] Testes automatizados de intenção (pytest + mock de Evolution API)

### Q3
- [ ] Dashboard de analytics: taxa de qualificação, tempo médio, escalações por dia
- [ ] Integração HubSpot: leads qualificados sincronizados automaticamente
- [ ] Feedback loop: conversas escaladas revistas e usadas para melhorar prompts

### Q4
- [ ] Suporte a voz via WhatsApp Audio (Whisper → GPT-4o → TTS)
- [ ] Handoff bidirecional: humano pode "devolver" conversa ao agente
- [ ] SLA de resposta: alerta se agente demorar > 30s

---

## Riscos e mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Evolution API bloqueada pelo WhatsApp | Médio | Alto | Cloud API oficial como fallback; documentar migração |
| GPT-4o classifica intenção errada | Médio | Médio | Threshold de confiança, escalação automática se baixo |
| Dados PII no Supabase sem encriptação | Médio | Alto | Encriptação em repouso activada; ver secção segurança |
| n8n instance em baixo sem alertas | Baixo | Alto | Health check + alerta email via UptimeRobot |
| Sessão não fechada acumula dados indefinidamente | Médio | Médio | TTL de 24h configurável (`SESSION_TIMEOUT_HOURS`) |

---

## Indicadores de sucesso

| KPI | Alvo | Frequência de medição |
|-----|------|----------------------|
| Tempo de resposta (p95) | ≤ 5s | Contínuo |
| Uptime | ≥ 99% | Semanal |
| Taxa de escalação humana | ≤ 15% | Semanal |
| Leads qualificados com dados completos | 100% | Por sessão |
| Precisão de classificação de intenção | ≥ 90% | Mensal (amostra manual) |
