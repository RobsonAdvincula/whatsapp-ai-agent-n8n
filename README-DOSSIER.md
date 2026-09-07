# Dossier — WhatsApp AI Agent (n8n)

**Projecto:** whatsapp-ai-agent-n8n
**Repositório:** https://github.com/RobsonAdvincula/whatsapp-ai-agent-n8n
**Autor:** Robson Advincula
**Data de início:** 2026-03-27
**Padrão aplicado:** Wise Pirates Projeto-Padrão (ref. Medicapilar-Agente-IA)

---

## Resumo executivo

Agente WhatsApp production-ready construído com n8n, Evolution API e GPT-4o. Qualifica leads, integra novos clientes, responde a FAQs 24/7 e passa o controlo a um humano quando necessário. Em produção: resposta < 5s, ~8% de escalação para humano, 100% dos leads qualificados com dados estruturados capturados. O sistema é multi-cliente: a knowledge base, o prompt do agente e os critérios de escalação são todos configuráveis por cliente.

---

## Índice do dossier

| Pasta | Conteúdo |
|-------|---------|
| `01-planeamento/` | Plano estratégico 2026: fases, KPIs, stack |
| `02-arquitectura/` | Diagrama do fluxo de mensagens com mermaid, integrações |
| `03-seguranca-e-privacidade/` | Avaliação Lethal Trifecta: PII WhatsApp, credenciais, RGPD |
| `04-observabilidade/` | Logging n8n, métricas Supabase, alertas de erro |
| `05-autenticacao/` | Gestão de API keys, RBAC Supabase, segurança Evolution API |
| `06-avaliacao-baterias/` | Métricas de produção: latência, escalação, qualificação |
| `07-deploy-e-operacao/` | Runbook completo: Docker, n8n, Evolution API, Supabase |
| `08-cliente-e-demo/` | Guia de demo e onboarding de novo cliente |
| `09-decisoes-e-licoes/` | ADRs: n8n vs código, GPT-4o vs alternativas, Evolution API |
| `codigo/` | Snapshot do workflow e lógica central |

---

## Ficheiros raiz

| Ficheiro | Descrição |
|----------|-----------|
| `plan.md` | Plano de projecto com fases e critérios de sucesso |
| `output.md` | Resultados de produção, schema Supabase, artefactos |
| `README.md` | README público do repositório |
| `.env.example` | Template de variáveis de ambiente |
| `examples/knowledge-base.json` | Base de conhecimento de exemplo |

---

## Estado actual

- Em produção com resultados validados
- Resposta < 5s, escalação ~8%, leads 100% estruturados
- Pronto para multitenancy e integração CRM

---

## Contacto

Robson Advincula — [linkedin.com/in/robsonadvincula](https://linkedin.com/in/robsonadvincula)
