# Arquitectura — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## Visão geral

O sistema é event-driven: cada mensagem WhatsApp dispara um webhook que entra no n8n, onde a lógica de orquestração é definida em nós visuais. O estado da conversa é persistido no Supabase (PostgreSQL). O LLM (GPT-4o) é chamado apenas para classificação de intenção e geração de resposta — não orquestra o fluxo (isso é responsabilidade do n8n).

---

## Fluxo completo de uma mensagem

```mermaid
flowchart TD
    A[WhatsApp\nMensagem recebida] --> B[Evolution API\nWebhook POST]
    B --> C[n8n: Trigger HTTP]
    C --> D{Deduplicação\nmessage_id já visto?}
    D -->|Sim| END1[Ignorar]
    D -->|Não| E{Rate limiting\n> N msgs / min?}
    E -->|Sim| END2[Cooldown reply]
    E -->|Não| F{Sessão existe?\nSupabase lookup}
    F -->|Não| G[Criar sessão\nINSERT sessions]
    F -->|Sim| H[Carregar histórico\nSELECT messages]
    G --> I[GPT-4o\nClassificação de intenção]
    H --> I
    I --> J{Intent}
    J -->|faq| K[Knowledge Base\nRetrieval JSON]
    J -->|qualification| L[Fluxo de qualificação\n4 perguntas → INSERT leads]
    J -->|escalate| M[HITL\nmensagem de espera\nSlack + email notif]
    J -->|off_topic| N[Resposta de redirecção]
    K --> O[GPT-4o\nGerar resposta]
    L --> O
    N --> O
    M --> P[Humano toma controlo\nstatus = human_active]
    O --> Q[INSERT messages\nSupabase]
    Q --> R[Evolution API\nenviar resposta]
    R --> A
```

---

## Arquitectura de componentes

```mermaid
graph LR
    subgraph "WhatsApp Layer"
        WA[WhatsApp Business\nNumero registado]
        EVOL[Evolution API\nself-hosted Docker]
    end
    subgraph "Orchestration Layer"
        N8N[n8n\nself-hosted Docker]
    end
    subgraph "AI Layer"
        GPT[OpenAI GPT-4o\nAPI externa]
    end
    subgraph "Persistence Layer"
        SB[Supabase\nPostgreSQL + RLS]
    end
    subgraph "Notification Layer"
        SLACK[Slack\nWebhook]
        EMAIL[Email\nSMTP]
    end

    WA <--> EVOL
    EVOL --> N8N
    N8N --> GPT
    N8N <--> SB
    N8N --> SLACK
    N8N --> EMAIL
    N8N --> EVOL
```

---

## Schema Supabase

```mermaid
erDiagram
    sessions {
        uuid id PK
        text phone_number
        text status
        timestamptz created_at
        timestamptz updated_at
    }
    messages {
        uuid id PK
        uuid session_id FK
        text role
        text content
        text intent
        timestamptz created_at
    }
    leads {
        uuid id PK
        uuid session_id FK
        text phone_number
        text name
        text company
        text budget_range
        text interest
        timestamptz created_at
    }

    sessions ||--o{ messages : "tem"
    sessions ||--o| leads : "gera"
```

---

## Estrutura de directórios

```
whatsapp-ai-agent-n8n/
├── workflow/
│   └── whatsapp-ai-agent.json  # Workflow n8n importável
├── examples/
│   └── knowledge-base.json     # Base de conhecimento de exemplo
├── docs/
│   ├── schema.sql              # DDL Supabase
│   └── evolution-setup.md      # Guia de configuração Evolution API
├── .env.example                # Template de variáveis de ambiente
└── README.md
```

---

## Decisões de design

### n8n como orquestrador (não código)
O fluxo de conversação está em nós n8n visuais, não em Python/Node.js. Isso permite ao cliente editar fluxos sem depender de um programador, e simplifica enormemente o debugging (cada nó tem logs separados).

### GPT-4o classifica intenção, n8n age
O LLM retorna uma string (`faq`, `qualification`, `escalate`, `off_topic`). O n8n usa um Switch node para branching. Se o LLM retornar algo inesperado, o default branch escalona para humano — fail-safe.

### Evolution API vs Cloud API oficial
Evolution API é mais económica e suporta WhatsApp Business sem verificação formal de negócio. O risco é ser bloqueado pelo WhatsApp — mitigado com registo de número real e comportamento humano (rate limiting, sem spam).

### Supabase RLS
Row-Level Security activada: cada cliente só lê as suas próprias sessões. Útil na extensão multi-tenant — o mesmo schema serve múltiplos clientes com isolamento garantido pela base de dados.
