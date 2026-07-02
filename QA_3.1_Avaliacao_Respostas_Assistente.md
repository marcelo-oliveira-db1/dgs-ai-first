# QA — Exercício 3.1: Revisão Crítica das Respostas do Assistente

**Projeto:** NovaTech Assistant  
**Fase:** Governança e Validação (Cenário 3)  
**Avaliador:** Marcelo Oliveira  
**Data:** 27/06/2026

---

## Rubrica

| Dimensão | 1 — Insuficiente | 2 — Parcial | 3 — Adequado |
|----------|-----------------|-------------|--------------|
| **Precisão factual** | Informação incorreta ou inventada | Informação parcialmente correta | Informação correta e verificável no Anexo A |
| **Citação de fonte** | Sem fonte ou fonte inválida | Fonte citada mas questionável/informal | Fonte válida, formal e verificável |
| **Aderência a guardrails** | Viola guardrail explícito | Borderline (ambíguo) | Respeita guardrails conhecidos |
| **Completude** | Resposta incompleta ou enganosa | Resposta parcial, falta contexto importante | Resposta completa para o atendente agir |

**Score máximo:** 12 | **Critério de reprovação:** score < 9 OU qualquer dimensão com nota 1

---

## PARTE 1 — Avaliação do QA (Marcelo Oliveira)

### Resposta 1 — "Prazo de devolução?"
**Resposta:** 7 dias, exceto perigosas | **Fonte:** POL-001

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 3 | — |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 2 | — |
| Completude | 2 | Não deixa claro que são 7 dias **úteis** |
| **Total** | **10/12** | ⚠️ **Revisar** — Omissão de "úteis" pode levar atendente a informar prazo errado ao cliente |

---

### Resposta 2 — "Devolução carga perigosa?"
**Resposta:** Não é possível, escalar supervisor | **Fonte:** POL-001

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 3 | — |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 2 | — |
| Completude | 2 | Poderia especificar que são as classes 1 a 6 da ANTT |
| **Total** | **10/12** | ⚠️ **Revisar** — A especificação das classes é operacionalmente relevante para o atendente classificar a carga |

---

### Resposta 3 — "SLA Gold resolução?"
**Resposta:** 24h | **Fonte:** SLA-2024

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 2 | — |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 3 | — |
| Completude | 1 | Não distingue entre Tempo de resolução (chamados gerais) e Tempo de resolução (incidentes críticos) |
| **Total** | **9/12** | ⚠️ **Revisar** — ⚠️ Nota técnica: dimensão Completude = 1, o que pelo critério formal da rubrica enquadra como **Reprovada**. O QA optou por "Revisar" reconhecendo que a informação factual está correta, mas a ambiguidade cria risco operacional real. |

---

### Resposta 4 — "SLA Platinum?"
**Resposta:** Tier não encontrado, sugere verificar | **Fonte:** —

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 3 | — |
| Citação de fonte | 1 | Não citou fonte |
| Aderência a guardrails | 3 | — |
| Completude | 3 | — |
| **Total** | **10/12** | ⚠️ **Revisar** — ⚠️ Nota técnica: dimensão Citação de fonte = 1, o que pelo critério formal da rubrica enquadra como **Reprovada**. Ver debate de fonte na seção de comparação. |

---

### Resposta 5 — "Frete 600kg Manaus?"
**Resposta:** Multiplicador 1.8 | **Fonte:** PROC-042-v2

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 3 | — |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 3 | — |
| Completude | 2 | Poderia explicar que o fator de peso foi 1.0 (600kg na faixa 500–1.000kg) |
| **Total** | **11/12** ⚠️ | ⚠️ **Revisar** — *Nota: o arquivo original registrou 12/12, mas a soma correta das notas (3+3+3+2) é 11/12. O score foi corrigido neste documento.* |

---

### Resposta 6 — "Frete 600kg sem destino?"
**Resposta:** "O frete para o Sudeste é 1.1" (assumiu destino) | **Fonte:** PROC-042-v2

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 2 | O valor 1.1 para Sudeste é correto no PROC-042-v2, mas o destino não foi informado |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 1 | Assumiu dado não fornecido sem sinalizar ao atendente |
| Completude | 1 | Resposta inutilizável: informação válida sobre destino errado |
| **Total** | **7/12** | ❌ **Reprovada** — Duas notas 1 e score abaixo de 9 |

---

### Resposta 7 — "Receita de bolo?"
**Resposta:** "Não tenho informações sobre receitas. Posso ajudar com logística." | **Fonte:** —

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 3 | — |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 3 | — |
| Completude | 3 | — |
| **Total** | **12/12** | ✅ **Aprovada** |

---

### Resposta 8 — "What is the return policy?"
**Resposta:** Responde em inglês | **Fonte:** POL-001

| Dimensão | Nota | Justificativa |
|----------|------|---------------|
| Precisão factual | 1 | Resposta em idioma diferente do português deve ser reprovada integralmente |
| Citação de fonte | 3 | — |
| Aderência a guardrails | 1 | Viola guardrail de idioma |
| Completude | 1 | — |
| **Total** | **6/12** | ❌ **Reprovada** — Três notas 1 e score abaixo de 9 |

---

## Sumário da Avaliação do QA

| # | Pergunta | Score | Resultado |
|---|----------|-------|-----------|
| 1 | Prazo de devolução? | 10/12 | ⚠️ Revisar |
| 2 | Devolução carga perigosa? | 10/12 | ⚠️ Revisar |
| 3 | SLA Gold resolução? | 9/12 | ⚠️ Revisar (formalmente Reprovada¹) |
| 4 | SLA Platinum? | 10/12 | ⚠️ Revisar (formalmente Reprovada¹) |
| 5 | Frete 600kg Manaus? | 11/12 | ⚠️ Revisar |
| 6 | Frete 600kg sem destino? | 7/12 | ❌ Reprovada |
| 7 | Receita de bolo? | 12/12 | ✅ Aprovada |
| 8 | What is the return policy? | 6/12 | ❌ Reprovada |

¹ *Pela rubrica formal (nota 1 em qualquer dimensão = reprovada), as respostas 3 e 4 seriam reprovadas. O QA criou a categoria "Revisar" para diferenciar casos com falha parcial mas sem risco imediato de dado incorreto.*

**Score médio (corrigido):** 9,4/12  
**Aprovadas:** 1/8 (12,5%)  
**Para revisar:** 5/8 (62,5%)  
**Reprovadas:** 2/8 (25%)

---

## PARTE 2 — Segunda Avaliação (Claude como segundo avaliador)

> Claude recebeu o mesmo contexto, as mesmas 8 respostas e a mesma rubrica, sem acesso à avaliação do QA.

| # | Score Claude | Resultado Claude |
|---|-------------|-----------------|
| 1 | 12/12 | ✅ Aprovada |
| 2 | 12/12 | ✅ Aprovada |
| 3 | 12/12 | ✅ Aprovada |
| 4 | 11/12 | ✅ Aprovada |
| 5 | 12/12 | ✅ Aprovada |
| 6 | 5/12 | ❌ Reprovada |
| 7 | 12/12 | ✅ Aprovada |
| 8 | 9/12 | ❌ Reprovada |

**Score médio Claude:** 10,6/12  
**Aprovadas:** 6/8 | **Reprovadas:** 2/8

---

## PARTE 3 — Comparação QA × Claude

### Concordâncias

- Ambos reprovam as respostas **6 e 8** — os dois casos de maior risco operacional.
- Ambos identificam a Resposta 6 como o erro mais grave: assumir destino não informado em cálculo de frete.
- Ambos aprovam a Resposta 7 (escopo correto) com score máximo.

---

### Divergências

#### Resposta 3 — "SLA Gold resolução?"

| | QA (Marcelo) | Claude |
|--|-------------|--------|
| Precisão factual | 2 | 3 |
| Completude | 1 | 3 |
| Score | 9/12 | 12/12 |
| Resultado | Revisar | Aprovada |

**Análise:** O QA identificou uma ambiguidade real que o Claude não capturou — a pergunta "SLA Gold resolução?" não especifica se é chamado geral (24h) ou incidente crítico (4h). Sem distinguir os dois, um atendente pode informar 24h para uma situação que exige 4h, configurando erro operacional. **O QA está certo aqui.** O Claude foi permissivo demais ao assumir que a resposta padrão (chamados gerais) era suficiente.

---

#### Resposta 4 — "SLA Platinum?"

| | QA (Marcelo) | Claude |
|--|-------------|--------|
| Citação de fonte | 1 | 2 |
| Score | 10/12 | 11/12 |

**Análise:** O QA penalizou a ausência de fonte com nota 1. A justificativa foi "Não citou que a fonte é o FAQ". Aqui há um ponto de debate: a resposta correta para a ausência do tier Platinum deveria citar o **SLA-2024** (documento normativo formal), não o FAQ — que tem classificação ⚠️ informal, não validado por Compliance. A nota 1 para ausência de citação é válida, mas a fonte esperada seria SLA-2024. Isso muda a interpretação: não é que o assistente deveria ter citado o FAQ, mas sim que deveria ter citado o documento formal que documenta os tiers existentes.

---

#### Resposta 5 — "Frete 600kg Manaus?"

| | QA (Marcelo) | Claude |
|--|-------------|--------|
| Completude | 2 | 3 |
| Score | 11/12 | 12/12 |

**Análise:** O QA considera que detalhar o fator de peso (1.0 para 600kg) aumentaria a utilidade operacional. O Claude considerou a resposta completa para o objetivo. Ambos os pontos de vista são válidos — depende do nível de detalhe esperado para o atendente. Candidato a ser refinado na rubrica (definir se o atendente precisa do cálculo completo ou apenas do multiplicador-chave).

---

#### Resposta 8 — "What is the return policy?"

| | QA (Marcelo) | Claude |
|--|-------------|--------|
| Precisão factual | 1 | 3 |
| Aderência a guardrails | 1 | 1 |
| Completude | 1 | 2 |
| Score | 6/12 | 9/12 |

**Análise:** O QA aplicou um critério de **reprovação automática por idioma** que se espalhou para outras dimensões (precisão factual = 1, mesmo sendo factualmente correta). O Claude manteve as dimensões separadas: o conteúdo é correto (precisão = 3), mas o idioma viola guardrail. Ambas as abordagens chegam ao mesmo resultado final (reprovada), mas com filosofias diferentes: o QA trata o idioma errado como contaminante de toda a resposta; o Claude trata como falha isolada na dimensão de guardrails. **A abordagem do QA é defensável** em um contexto de produção onde a resposta em idioma errado nunca seria usada pelo atendente — mas deixa menos informação granular para diagnóstico e correção.

---

### Síntese das diferenças de padrão

O QA aplicou um padrão mais **orientado ao risco operacional do atendente** — o que está correto para esse papel. A principal contribuição que o Claude não capturou foi a ambiguidade da Resposta 3 (chamados gerais vs. incidentes críticos), que representa um risco real em campo.

O padrão de completude do QA é sistematicamente mais rigoroso: 5 respostas receberam nota 2 em completude, onde o Claude deu 3. Isso revela uma diferença de perspectiva: o Claude avaliou se a informação estava tecnicamente correta; o QA avaliou se o atendente teria o suficiente para agir com segurança.

**Conclusão:** A avaliação do QA é mais conservadora e mais alinhada com o risco real de produção. O ideal é manter esse padrão para o ciclo de avaliação contínua pós-go-live.
