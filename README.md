# WhatsApp AI Agent — n8n

> A production-ready AI agent for WhatsApp built with n8n, Evolution API, and LLMs. Handles customer screening, onboarding, and 24/7 support — with human handoff when needed.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![Evolution API](https://img.shields.io/badge/Evolution_API-WhatsApp-green)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-blue)
![Supabase](https://img.shields.io/badge/Supabase-database-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## What It Does

A fully automated WhatsApp agent that:

- **Qualifies leads** with a structured conversation flow
- **Onboards new customers** by collecting and storing their data
- **Answers FAQs** 24/7 using a knowledge base
- **Escalates to a human** when confidence is low or the user requests it
- **Remembers context** across conversations using Supabase

---

## Architecture

```mermaid
flowchart TD
    A[📱 WhatsApp\nIncoming Message] --> B[Evolution API\nWebhook]
    B --> C[n8n\nOrchestrator]

    C --> D{Session\nExists?}
    D -->|No| E[Create Session\nSupabase]
    D -->|Yes| F[Load Context\nSupabase]

    E --> G[LLM Agent\nGPT-4o]
    F --> G

    G --> H{Intent\nClassification}

    H -->|FAQ| I[Knowledge Base\nRetrieval]
    H -->|Lead Qualification| J[Qualification Flow]
    H -->|Escalate| K[Human Handoff\nNotification]
    H -->|Out of scope| L[Redirect Message]

    I --> M[Generate Response]
    J --> M
    K --> N[🧑 Human Agent\nTakes Over]
    L --> M

    M --> O[Save to Supabase\nconversation log]
    O --> P[Send via Evolution API]
    P --> A
```

---

## Features

### Conversation Memory
Every message is stored in Supabase with session context. The agent knows what was discussed previously — no need to repeat information.

### Intent Classification
The LLM classifies each message before responding:
- `faq` — answered from knowledge base
- `qualification` — structured lead flow triggered
- `escalate` — human agent notified immediately
- `off_topic` — politely redirected

### Human-in-the-Loop (HITL)
When confidence is below threshold or the user asks for a human:
1. Agent sends a holding message
2. Slack/email notification sent to the team
3. Human takes over the WhatsApp conversation directly
4. Session flagged as `human_active`

### Rate Limiting & Anti-Spam
- Message deduplication by WhatsApp message ID
- Cooldown between responses (configurable)
- Ignores group messages and status updates

---

## Stack

| Component | Tool |
|-----------|------|
| WhatsApp Integration | [Evolution API](https://github.com/EvolutionAPI/evolution-api) |
| Workflow Orchestration | [n8n](https://n8n.io) |
| LLM | OpenAI GPT-4o |
| Database & Auth | [Supabase](https://supabase.com) (Postgres + RBAC) |
| Human Notifications | Slack / Email |
| Hosting | Docker + Linux VPS |

---

## Setup

### Prerequisites
- n8n instance (self-hosted recommended)
- Evolution API instance with WhatsApp connected
- Supabase project
- OpenAI API key
- VPS with Docker

### 1. Clone and configure

```bash
git clone https://github.com/RobsonAdvincula/whatsapp-ai-agent-n8n.git
cd whatsapp-ai-agent-n8n
cp .env.example .env
```

### 2. Set up Supabase

```bash
# Run migrations
psql -U postgres -d your_db -f docs/schema.sql
```

### 3. Deploy Evolution API

```bash
docker-compose up -d
```

See [`docs/evolution-setup.md`](docs/evolution-setup.md) for connecting your WhatsApp number.

### 4. Import workflow

1. Open n8n → **Workflows → Import**
2. Upload `workflow/whatsapp-ai-agent.json`
3. Set credentials and environment variables

### 5. Configure knowledge base

Edit `examples/knowledge-base.json` with your FAQ content. The agent uses this as its primary source for answering questions.

---

## Conversation Flow

```
User: "Olá, quero saber mais sobre os vossos serviços"

Agent: "Olá! 👋 Bem-vindo. Posso ajudá-lo com informações sobre os nossos
       serviços, preços ou agendamento. O que prefere?"

User: "Quanto custa?"

Agent: [Retrieves from knowledge base] "Os nossos planos começam em €49/mês..."

User: "Quero falar com uma pessoa"

Agent: "Claro! Vou chamar um dos nossos consultores. Um momento ⏳"
       [HITL triggered — human notified]
```

---

## Environment Variables

```env
EVOLUTION_API_URL=https://your-evolution-instance.com
EVOLUTION_API_KEY=your_evolution_api_key
WHATSAPP_INSTANCE=your_instance_name
OPENAI_API_KEY=your_openai_api_key
SUPABASE_URL=https://yourproject.supabase.co
SUPABASE_SERVICE_KEY=your_service_key
HUMAN_HANDOFF_EMAIL=team@yourcompany.com
CONFIDENCE_THRESHOLD=0.75
```

---

## Results

Deployed in production environments:

- **Response time:** < 5 seconds average
- **24/7 availability:** 100% uptime (hosted on VPS)
- **Human escalation rate:** ~8% of conversations
- **Lead qualification:** structured data captured for 100% of qualified leads

---

## License

MIT — free to use, adapt, and build on.

---

*Built by [Robson Advincula](https://linkedin.com/in/robsonadvincula) — AI & Automation Consultant*
