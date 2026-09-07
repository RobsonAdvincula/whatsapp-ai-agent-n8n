# Demo e Onboarding de Cliente — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27
**Público-alvo:** PMEs que perdem leads por falta de resposta rápida; donos de negócio sem equipa técnica

---

## Narrativa da demonstração

### Ponto de entrada (problema)

> "Quantas vezes alguém enviou mensagem no WhatsApp fora do horário, ficou sem resposta, e comprou à concorrência? Cada mensagem sem resposta em menos de 5 minutos tem 80% menos probabilidade de converter. O vosso agente de IA responde em 3 segundos — às 3 da manhã se necessário."

### A proposta de valor

> "O agente não é apenas um chatbot de FAQ. Ele qualifica os leads — pergunta o nome, empresa, necessidade e orçamento — e guarda tudo no vosso CRM. Quando um prospect precisa de falar com alguém, o agente avisa a vossa equipa em segundos. E 92% das conversas são resolvidas sem intervenção humana."

---

## Roteiro da demo ao vivo (20 minutos)

### Parte 1 — Demo de conversa (10 min)

Usar um número WhatsApp de teste. O apresentador envia mensagens, o agente responde ao vivo.

**Fluxo 1 — FAQ (mostrar velocidade)**
```
[Apresentador]: "Olá, quais são os vossos preços?"
[Agente, ~3s]: "Olá! Os nossos planos começam em €49/mês (Starter), €149/mês
                (Professional) e preço personalizado para Enterprise. Gostava
                de saber mais sobre algum plano específico?"
```

**Fluxo 2 — Qualificação de lead**
```
[Apresentador]: "Tenho interesse nos vossos serviços para a minha empresa"
[Agente]: "Excelente! Para melhor ajudar, pode dizer-me o seu nome?"
[Apresentador]: "João Silva"
[Agente]: "Obrigado, João! E o nome da empresa?"
[Apresentador]: "Silva & Associados Lda"
[Agente]: "Perfeito. Que solução está a procurar — automatização, suporte ao
           cliente, ou outra coisa?"
[Apresentador]: "Automatização de processos"
[Agente]: "Óptimo. Qual é o orçamento mensal que tem em mente?"
[Apresentador]: "Entre 200 e 500€"
[Agente]: "João, guardei os vossos dados. Um dos nossos consultores vai
           entrar em contacto em breve. Há mais alguma coisa em que possa
           ajudar?"
```

Enquanto o fluxo decorre, mostrar no Supabase Studio em tempo real:
- Sessão criada em `sessions`
- Mensagens a aparecer em `messages`
- Lead inserido em `leads` após última resposta

**Fluxo 3 — Escalação para humano**
```
[Apresentador]: "Quero cancelar a minha subscrição"
[Agente]: "Entendo. Vou chamar um dos nossos consultores que vai poder
           ajudá-lo directamente. Um momento ⏳"
[Slack/email: notificação recebida em < 5s com número do cliente]
```

### Parte 2 — Bastidores no n8n (5 min)

Abrir o n8n e mostrar o workflow:
1. "Aqui é onde cada mensagem chega — o webhook da Evolution API"
2. "Este nó verifica se já existe sessão para este número"
3. "Aqui o GPT-4o classifica a intenção — em menos de 2 segundos"
4. "E aqui o Switch decide o que fazer: FAQ, qualificação, escalação, ou off-topic"
5. "Podem editar qualquer nó sem programar. Se querem mudar uma pergunta da qualificação, é só editar o texto aqui"

### Parte 3 — Métricas de produção (5 min)

Mostrar dashboard de analytics (Supabase views):
- "Esta semana: 312 conversas, 27 leads qualificados, 25 escalações (8%)"
- "Tempo médio de resposta: 3.8 segundos"
- "Custo estimado OpenAI este mês: €12"

---

## Onboarding de novo cliente (passo a passo)

### Semana 1 — Setup técnico

**Dia 1–2:** Infraestrutura
- [ ] Criar VPS (Hetzner CX21, ~€5/mês)
- [ ] Instalar Docker + Docker Compose
- [ ] Deploy n8n + Evolution API
- [ ] Configurar HTTPS com Certbot + nginx

**Dia 3:** Supabase
- [ ] Criar projecto Supabase
- [ ] Executar `docs/schema.sql`
- [ ] Activar RLS em todas as tabelas
- [ ] Guardar `SUPABASE_URL` e `SUPABASE_SERVICE_KEY`

**Dia 4:** WhatsApp e credenciais
- [ ] Registar número WhatsApp na Evolution API
- [ ] Ler QR code para ligar WhatsApp
- [ ] Configurar webhook
- [ ] Criar conta OpenAI e obter API key

**Dia 5:** Workflow e knowledge base
- [ ] Importar `workflow/whatsapp-ai-agent.json` no n8n
- [ ] Configurar todas as credenciais
- [ ] Personalizar `examples/knowledge-base.json` com FAQs do cliente
- [ ] Configurar Slack/email para notificações HITL

### Semana 2 — Testes e go-live

**Dia 1–2:** Testes de aceitação
- [ ] Testar todos os fluxos de intenção com número interno
- [ ] Verificar que leads são guardados correctamente no Supabase
- [ ] Verificar que notificações HITL chegam à equipa
- [ ] Testar rate limiting com envio rápido de mensagens

**Dia 3:** Go-live
- [ ] Confirmar com cliente que o número de produção está ligado
- [ ] Activar workflow n8n (toggle ON)
- [ ] Monitorizar primeiras 100 conversas de perto
- [ ] Ajustar knowledge base com base em perguntas reais

**Dia 4–5:** Handoff
- [ ] Treinar equipa do cliente a gerir HITL
- [ ] Documentar como editar FAQs na knowledge base
- [ ] Configurar alertas de uptime (UptimeRobot)
- [ ] Entregar credenciais de acesso ao n8n e Supabase

---

## Personalização por cliente

| Elemento | Como personalizar |
|---------|------------------|
| FAQs | Editar `examples/knowledge-base.json` |
| Prompt do agente | Nó OpenAI no n8n — System prompt |
| Perguntas de qualificação | Nó "Qualification Flow" no n8n |
| Triggers de escalação | `knowledge-base.json` → `escalation_triggers` |
| Mensagem de boas-vindas | Nó de boas-vindas no n8n |
| Idioma | Prompt do agente — instruir em PT/EN/ES |

---

## Preço e ROI estimado

| Custo | Valor mensal |
|-------|-------------|
| VPS Hetzner CX21 | €5 |
| OpenAI GPT-4o (1.000 conv/mês) | €15–30 |
| Supabase (free tier) | €0 |
| n8n self-hosted | €0 |
| **Total infra** | **~€35/mês** |

| Benefício | Estimativa |
|-----------|-----------|
| Leads recuperados fora de horário | +20–40% |
| Horas de equipa poupadas (resposta FAQ) | 2–5h/semana |
| Custo de uma hora de equipa | €15–25 |
| **ROI mensal estimado** | **€120–500+** |
