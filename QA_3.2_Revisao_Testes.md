# QA — Exercício 3.2: Revisão Crítica dos Testes Gerados por IA

**Projeto:** NovaTech Assistant  
**Fase:** Governança e Validação (Cenário 3)  
**Avaliador:** Marcelo Oliveira  
**Data:** 27/06/2026

---

## PARTE 1 — Avaliação Própria

### Teste 1 — Assertions vagas

```typescript
// Teste 1 — assertions vagas
describe('query endpoint', () => {
  it('should return a response', async () => {
    const res = await request(app).post('/api/query').send({ question: 'prazo devolução' });
    expect(res.status).toBe(200);
    expect(res.body).toBeDefined();
  });
});
```

**O que testa:**
Verifica apenas que o endpoint responde com status 200 e que o body existe (não é `undefined`).

**O que falha em testar:**
- Não verifica se a resposta contém a informação correta (o prazo de 7 dias úteis).
- Não verifica se o campo `source_document` está presente (requisito de structured output).
- Não verifica se a resposta menciona a exceção de carga perigosa.
- Não verifica o formato da resposta (campos obrigatórios: `answer`, `source_document`, `confidence_score`).
- `res.body` poderia ser `{}` ou `{ error: "internal server error" }` e o teste passaria.

**Risco se o teste passar com código errado:**
Alto. O endpoint poderia retornar respostas sem fonte, sem conteúdo correto, ou com alucinação — e o teste daria verde. É um teste de "o servidor está vivo", não de "o assistente funciona".

**Classificação:** Insuficiente — teste de smoke, não de comportamento.

---

### Teste 2 — Dados irreais (não exercitam o domínio)

```typescript
// Teste 2 — dados irreais (não exercitam o domínio)
describe('query endpoint edge cases', () => {
  it('should handle empty question', async () => {
    const res = await request(app).post('/api/query').send({ question: '' });
    expect(res.status).toBe(400);
  });
});
```

**O que testa:**
Verifica que uma pergunta vazia retorna HTTP 400. É um teste de validação de input.

**O que falha em testar:**
- Não testa nenhuma pergunta real do domínio de logística (carga perigosa, SLA, frete especial).
- Não testa comportamento com perguntas ambíguas, fora do escopo, ou em outro idioma.
- Não verifica o corpo do erro (a mensagem de erro retornada ao atendente).
- Não cobre edge cases relevantes: pergunta com apenas espaços, pergunta extremamente longa, pergunta em inglês, pergunta sobre dados sensíveis.
- O conjunto de edge cases é trivialmente pequeno para um endpoint que é o coração do produto.

**Risco se o teste passar com código errado:**
Médio. O teste poderia passar mesmo que o endpoint retorne 400 para qualquer razão (inclusive bugs não relacionados à validação). Além disso, não garante nada sobre o comportamento com inputs reais do domínio.

**Classificação:** Incompleto — testa apenas o caminho mais óbvio de input inválido, ignora o domínio.

---

### Teste 3 — Mock que mascara bug

```typescript
// Teste 3 — mock que mascara bug
describe('feedback endpoint', () => {
  it('should save feedback', async () => {
    const mockCreate = jest.fn().mockResolvedValue({ id: '123' });
    const res = await request(app).post('/api/feedback').send({
      queryId: 'q1', rating: 5, comment: 'great'
    });
    expect(res.status).toBe(200);
    expect(mockCreate).toHaveBeenCalled();
  });
});
```

**O que testa:**
Verifica que o endpoint de feedback retorna 200 e que `mockCreate` foi chamado.

**O que falha em testar — e por que é perigoso:**

Problema 1 — Mock não conectado ao código real: `mockCreate` é criado com `jest.fn()`, mas não há nenhuma instrução conectando esse mock à implementação real do `container.items.create` do CosmosDB. O mock existe no escopo do teste, mas o código do handler usa `require('@azure/cosmos')` diretamente. Portanto, `mockCreate` **nunca seria chamado** pelo código real — o `expect(mockCreate).toHaveBeenCalled()` falharia ou (pior) passaria por acaso se o módulo não for importado corretamente.

Problema 2 — Não verifica validação de input: o teste não envia `attendantEmail` (que o handler atual registra e que viola o AGENTS.md por ser dado pessoal). Com Zod, campos obrigatórios ausentes deveriam retornar 400 — mas o teste não cobre isso.

Problema 3 — Não verifica o que foi salvo: mesmo que o mock estivesse conectado, `toHaveBeenCalled()` não verifica *o quê* foi passado para o Cosmos. Um handler que salva um objeto vazio `{}` passaria no teste.

Problema 4 — **Usa `jest` em projeto Vitest:** O teste usa `jest.fn()`, mas o projeto usa Vitest (`vitest.config.ts` no Anexo C). Em Vitest, a função correta é `vi.fn()`. Isso não é apenas inconsistência de estilo — `jest` pode não estar disponível no contexto de execução, causando erro de runtime. **Este é um problema concreto de execução, não só de qualidade.**

**Risco se o teste passar com código errado:**
Muito alto. O teste dá falsa segurança de que o feedback está sendo salvo corretamente — mas o mock desconectado significa que nenhuma chamada real ao Cosmos foi verificada. Bug de persistência de dados passaria despercebido.

**Classificação:** Perigoso — mock permissivo e desconectado, com incompatibilidade de framework que pode mascarar falha silenciosa.

---

## PARTE 2 — Segunda Avaliação (Claude como segundo avaliador)

### Avaliação do Claude

**Teste 1:**
Concordância total. Claude acrescenta que a expressão `expect(res.body).toBeDefined()` é uma das assertions mais fracas possíveis em JavaScript: qualquer objeto, array vazio, string vazia ou número 0 passaria. O teste não garante absolutamente nada sobre a qualidade da resposta do assistente.

**Teste 2:**
Concordância. Claude enfatiza que o maior problema não é o que o teste testa (validação de input vazio é legítima), mas o que está *ausente*: não há nenhum teste de pergunta real de logística, o que significa que o conjunto de testes de integração está cego para o comportamento de domínio do produto.

**Teste 3:**
Concordância e adição de ponto. Claude identifica o mesmo conjunto de problemas e acrescenta: a ausência de `vi.mock('@azure/cosmos')` significa que, dependendo do ambiente de CI, a chamada real ao CosmosDB pode ser tentada — o que quebraria os testes em CI onde a connection string não está disponível. Isso torna o Teste 3 não apenas semanticamente errado, mas potencialmente não-executável em pipeline.

**Ponto adicional do Claude não identificado na avaliação própria:**
O Teste 3 não importa nem inicializa o handler corretamente. A função `feedbackHandler` é exportada do módulo, mas o teste usa `request(app)` — sugerindo que `app` é um objeto de servidor Express ou similar, mas o projeto usa Azure Functions, não Express. Isso indica que o scaffold de teste não está alinhado com a arquitetura real, o que pode fazer com que o teste não esteja testando o handler correto.

---

## PARTE 3 — Comparação QA × Claude

### Concordâncias

- Ambos identificam os 3 problemas centrais: assertions vagas (Teste 1), ausência de cobertura de domínio (Teste 2), mock desconectado (Teste 3).
- Ambos identificam o uso de `jest` em projeto Vitest como problema concreto (Teste 3).
- Classificação de risco idêntica: Teste 3 é o mais grave.

### Divergências

| Ponto | QA | Claude |
|-------|-----|--------|
| Teste 3 — risco em CI | Não mencionado | Mencionado: mock ausente pode causar chamada real ao Cosmos em CI |
| Teste 3 — scaffold | Não mencionado | Mencionado: `request(app)` pode não estar testando o handler correto para Azure Functions |

### Reflexão

A avaliação do Claude adicionou dois pontos relevantes sobre o Teste 3 que a avaliação própria não capturou — ambos relacionados ao impacto em CI/CD. Isso reforça o valor da revisão dupla: a avaliação humana focou nos problemas semânticos (o que o teste verifica), enquanto o Claude complementou com os impactos de runtime (o que acontece quando o teste é executado em pipeline).

---

## PARTE 4 — Teste 1 Reescrito

O Teste 1 reescrito verifica o conteúdo da resposta (o prazo correto e a citação de fonte), usa Vitest corretamente, e cobre o structured output obrigatório.

```typescript
// tests/integration/query/query-endpoint.test.ts
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { app } from '../../../src/app';

describe('query endpoint — prazo de devolução', () => {
  it('deve retornar prazo de 7 dias e citar POL-001', async () => {
    const res = await request(app)
      .post('/api/query')
      .send({ question: 'prazo devolução' });

    // Verifica status HTTP
    expect(res.status).toBe(200);

    // Verifica structured output: campos obrigatórios presentes
    expect(res.body).toHaveProperty('answer');
    expect(res.body).toHaveProperty('source_document');
    expect(res.body).toHaveProperty('confidence_score');

    // Verifica conteúdo correto: prazo de 7 dias
    expect(res.body.answer).toMatch(/7.*dias?\s+úteis/i);

    // Verifica citação de fonte correta
    expect(res.body.source_document).toMatch(/POL-001/i);

    // Verifica que confidence_score é um número válido
    expect(typeof res.body.confidence_score).toBe('number');
    expect(res.body.confidence_score).toBeGreaterThan(0);
    expect(res.body.confidence_score).toBeLessThanOrEqual(1);
  });

  it('deve mencionar exceção para cargas perigosas', async () => {
    const res = await request(app)
      .post('/api/query')
      .send({ question: 'prazo devolução' });

    expect(res.status).toBe(200);
    // A resposta completa deve sinalizar que cargas perigosas são exceção
    expect(res.body.answer).toMatch(/perigosa|excec|não\s+são\s+elegíveis/i);
  });
});
```
