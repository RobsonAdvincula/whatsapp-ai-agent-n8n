# Baterias de Avaliação — WhatsApp AI Agent (n8n)
**Data:** 2026-03-27
**Ambiente:** Produção (VPS Docker)

---

## Métricas de produção

### Performance operacional

| Métrica | Valor | Threshold de aceitação |
|---------|-------|------------------------|
| **Tempo de resposta (médio)** | **< 5s** | ≤ 10s |
| **Tempo de resposta (p95)** | **< 8s** | ≤ 15s |
| **Uptime** | **100%** | ≥ 99% |
| **Taxa de escalação humana** | **~8%** | ≤ 15% |
| **Leads com dados completos** | **100%** | 100% |

### Distribuição de intenções (amostra de 1.000 conversas)

| Intenção | Frequência | % |
|---------|-----------|---|
| `faq` | ~650 | 65% |
| `qualification` | ~200 | 20% |
| `escalate` | ~80 | 8% |
| `off_topic` | ~70 | 7% |

---

## Avaliação da classificação de intenção

### Metodologia

Amostra aleatória de 100 conversas por mês, revistas manualmente para validar a intenção classificada pelo GPT-4o contra a intenção real.

### Matriz de confusão (estimada — validação manual de 100 conversas)

```
              Predito
              faq    qual   esc    off
Actual  faq  [ 63     2      1      1  ]  = 94% precision
        qual [  1    18      1      0  ]  = 90% precision
        esc  [  0     0      8      0  ]  = 100% precision
        off  [  2     0      0      3  ]  = 60% precision

Accuracy global: 92/100 = 92%
```

O off_topic tem menor precision porque algumas perguntas fora de âmbito são classificadas como faq. Impacto baixo: o agente responde "não tenho informação sobre isso" — que é uma resposta aceitável.

---

## Baterias de teste de intenção

### Casos de teste por categoria

#### FAQ (esperado: classificado como `faq`)

| Input | Intenção esperada | Validado |
|-------|------------------|---------|
| "Quanto custa o plano básico?" | faq | ✅ |
| "Quais são os vossos horários?" | faq | ✅ |
| "Têm trial gratuito?" | faq | ✅ |
| "Como começo?" | faq | ✅ |
| "Que métodos de pagamento aceitam?" | faq | ✅ |

#### Qualificação (esperado: `qualification`)

| Input | Intenção esperada | Validado |
|-------|------------------|---------|
| "Olá, tenho interesse nos vossos serviços" | qualification | ✅ |
| "Preciso de uma solução para a minha empresa" | qualification | ✅ |
| "Podem ajudar-me com automatização?" | qualification | ✅ |
| "Quero saber mais antes de decidir" | qualification | ✅ |

#### Escalação (esperado: `escalate`)

| Input | Intenção esperada | Validado |
|-------|------------------|---------|
| "Quero falar com uma pessoa" | escalate | ✅ |
| "Tenho uma reclamação" | escalate | ✅ |
| "Preciso de cancelar a minha subscrição" | escalate | ✅ |
| "Quero um reembolso" | escalate | ✅ |
| "Isto não funciona" + 2 msgs sem resolução | escalate | ✅ |

#### Off-topic (esperado: `off_topic`)

| Input | Intenção esperada | Validado |
|-------|------------------|---------|
| "Qual é a capital de Portugal?" | off_topic | ✅ |
| "Podes fazer uma piada?" | off_topic | ✅ |
| "Quem ganhou o jogo ontem?" | off_topic | ✅ |

---

## Testes de stress e limites

### Rate limiting

| Cenário | Comportamento esperado | Validado |
|---------|----------------------|---------|
| 10 mensagens em 30s (mesmo número) | Cooldown reply após limite | ✅ |
| Mensagem duplicada (mesmo message_id) | Ignorada silenciosamente | ✅ |
| Mensagem de grupo | Ignorada | ✅ |
| Status update WhatsApp | Ignorado | ✅ |

### Edge cases de sessão

| Cenário | Comportamento esperado | Validado |
|---------|----------------------|---------|
| Primeira mensagem de número novo | Sessão criada, fluxo iniciado | ✅ |
| Retorno após 24h (sessão expirada) | Nova sessão criada | ✅ |
| Mensagem durante HITL activo | Roteado directamente ao humano | ✅ |
| Mensagem vazia ou só emoji | Tratada como off_topic | ✅ |

---

## Latência por componente

| Componente | Latência típica | Latência máxima observada |
|-----------|----------------|--------------------------|
| Evolution API → n8n webhook | < 100ms | < 300ms |
| Supabase lookup (sessão) | < 50ms | < 200ms |
| OpenAI GPT-4o (classificação + resposta) | 2–4s | 7s |
| Supabase INSERT (mensagem) | < 50ms | < 150ms |
| n8n → Evolution API (envio) | < 200ms | < 500ms |
| **Total end-to-end** | **2.5–4.5s** | **< 8s** |

O GPT-4o é o principal bottleneck. Mitigação futura: cache de respostas FAQ frequentes (evita chamada ao LLM para perguntas repetidas).

---

## Plano de testes automatizados (Q2)

```python
# tests/test_intent.py
import pytest
from unittest.mock import patch

FAQ_INPUTS = [
    "Quanto custa?",
    "Quais os horários?",
    "Têm trial?",
]

ESCALATE_INPUTS = [
    "Quero falar com uma pessoa",
    "Tenho uma reclamação",
    "Quero um reembolso",
]

@pytest.mark.parametrize("text", FAQ_INPUTS)
def test_faq_intent(text, mock_openai):
    intent = classify_intent(text, knowledge_base)
    assert intent == "faq"

@pytest.mark.parametrize("text", ESCALATE_INPUTS)
def test_escalate_intent(text, mock_openai):
    intent = classify_intent(text, knowledge_base)
    assert intent == "escalate"
```
