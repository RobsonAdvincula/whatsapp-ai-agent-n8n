# Snapshot de Código — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27

---

## Visão geral

O "código" deste projecto é principalmente um **workflow n8n** (JSON) e um **schema SQL**. Não há código Python ou Node.js customizado no caminho crítico — a lógica está nos nós visuais do n8n e nos prompts do GPT-4o.

---

## Artefactos principais

### `workflow/whatsapp-ai-agent.json`

Workflow n8n com os seguintes nós:

| Nó | Tipo | Função |
|----|------|--------|
| Webhook Trigger | Trigger HTTP | Recebe mensagens da Evolution API |
| Deduplication Check | Supabase → SELECT | Verifica se message_id já foi processado |
| Rate Limit Check | Function Node | Conta mensagens por número em janela de tempo |
| Session Lookup | Supabase → SELECT | Obtém sessão existente ou marca como nova |
| Create Session | Supabase → INSERT | Cria nova sessão se não existir |
| Load History | Supabase → SELECT | Carrega últimas N mensagens da sessão |
| Intent Classifier | OpenAI | Classifica intenção + gera resposta (JSON) |
| Intent Router | Switch | Branching por intenção: faq / qualification / escalate / off_topic |
| KB Retrieval | Function Node | Procura FAQ na knowledge base JSON |
| Qualification Flow | Set + Supabase | Gere estado do fluxo de 4 perguntas |
| HITL Notifier | Slack + Email | Envia notificação com número e contexto |
| Save Message | Supabase → INSERT | Persiste mensagem user + resposta agent |
| Save Lead | Supabase → INSERT | Persiste dados do lead quando qualificação completa |
| Send Reply | HTTP Request | Envia resposta via Evolution API REST |

### `examples/knowledge-base.json`

```json
{
  "company": "Acme Services Lda",
  "faqs": [
    {
      "question": "What are your prices?",
      "answer": "Our plans start at €49/month...",
      "tags": ["pricing", "plans", "cost"]
    }
  ],
  "escalation_triggers": ["speak to a human", "complaint", "refund", ...],
  "out_of_scope_response": "I'm here to help with questions about..."
}
```

### `docs/schema.sql`

```sql
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number TEXT NOT NULL,
  status TEXT DEFAULT 'active',
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES sessions(id),
  role TEXT NOT NULL,
  content TEXT NOT NULL,
  intent TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID REFERENCES sessions(id),
  phone_number TEXT NOT NULL,
  name TEXT,
  company TEXT,
  budget_range TEXT,
  interest TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## Prompt do agente (System Prompt — GPT-4o)

O prompt é o componente mais crítico do sistema. Estrutura:

```
Você é um assistente de atendimento ao cliente da [EMPRESA].

REGRAS:
- Responda sempre em português europeu
- Seja conciso e profissional
- Nunca invente informação — use apenas a knowledge base
- Se não souber responder, classifique como "escalate"

INTENÇÕES POSSÍVEIS:
- faq: pergunta sobre serviços, preços, horários, funcionalidades
- qualification: interesse em contratar, pedido de proposta, dúvidas sobre adequação
- escalate: pedido de humano, reclamação, reembolso, situação urgente
- off_topic: qualquer outra coisa não relacionada com os serviços

FORMATO DE RESPOSTA (JSON obrigatório):
{
  "intent": "faq|qualification|escalate|off_topic",
  "confidence": 0.0-1.0,
  "response": "texto da resposta ao utilizador",
  "qualification_complete": false,
  "lead_data": {}
}

KNOWLEDGE BASE:
[conteúdo do knowledge-base.json]
```

---

## Lógica de qualificação (Function Node)

```javascript
// n8n Function Node — Qualification Flow
const session = $('Session Lookup').first().json;
const userMessage = $('Webhook Trigger').first().json.body.data.message.conversation;
const aiResponse = JSON.parse($('Intent Classifier').first().json.choices[0].message.content);

// Determinar próxima pergunta com base no estado da sessão
const qualificationState = session.qualification_state || { step: 0, data: {} };

const questions = [
  "Qual é o seu nome?",
  "E o nome da sua empresa?",
  "Que tipo de solução está à procura?",
  "Qual é o orçamento mensal que tem em mente?"
];

const fields = ['name', 'company', 'interest', 'budget_range'];

if (qualificationState.step < questions.length) {
  // Guardar resposta da pergunta anterior
  if (qualificationState.step > 0) {
    qualificationState.data[fields[qualificationState.step - 1]] = userMessage;
  }

  // Próxima pergunta
  const nextQuestion = questions[qualificationState.step];
  qualificationState.step++;

  return [{
    json: {
      response: nextQuestion,
      qualification_complete: false,
      qualification_state: qualificationState
    }
  }];
} else {
  // Qualificação completa
  qualificationState.data[fields[fields.length - 1]] = userMessage;
  return [{
    json: {
      response: "Obrigado! Os seus dados foram registados. Um consultor vai contactá-lo em breve.",
      qualification_complete: true,
      lead_data: qualificationState.data
    }
  }];
}
```

---

## Pontos de extensão

### Adicionar nova FAQ
Editar `examples/knowledge-base.json` — adicionar entrada ao array `faqs`. Não é necessário reiniciar o n8n.

### Adicionar nova língua
No System Prompt, adicionar: "Se o utilizador escrever em inglês, responda em inglês. Se em espanhol, responda em espanhol."

### Adicionar campo de qualificação
Na lógica do Function Node, adicionar à array `questions` e `fields`. Re-importar workflow ou editar nó directamente no n8n.

### Integrar com CRM (HubSpot)
Após o nó "Save Lead", adicionar nó HTTP Request para a API do HubSpot:
```
POST https://api.hubapi.com/crm/v3/objects/contacts
Authorization: Bearer {HUBSPOT_API_KEY}
Body: {"properties": {"phone": "...", "company": "...", "firstname": "..."}}
```

---

## Testes manuais executados em produção

| Cenário | Resultado |
|---------|-----------|
| Mensagem FAQ → resposta correcta | ✅ |
| Fluxo de qualificação completo (4 passos) | ✅ |
| Lead guardado no Supabase após qualificação | ✅ |
| Escalação → notificação Slack recebida em < 5s | ✅ |
| Mensagem off-topic → resposta de redirecção | ✅ |
| Mensagem duplicada (mesmo message_id) → ignorada | ✅ |
| Rate limiting (10 msgs em 30s) → cooldown reply | ✅ |
| Sessão expirada (> 24h) → nova sessão criada | ✅ |
| Mensagem de grupo → ignorada | ✅ |
