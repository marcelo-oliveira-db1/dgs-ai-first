# QA — Exercício 2.3
# SKILL.md: create-integration-test + Checklist de Revisão

---

## Parte 1 — SKILL.md (`skills/artifact/create-integration-test.md`)

```markdown
# SKILL: create-integration-test

## Quando usar esta skill

Use esta skill sempre que precisar criar um **teste de integração** para um endpoint ou serviço
do NovaTech Assistant. Frases-ativação típicas:

- "Escreva um teste de integração para o handler de query"
- "Crie testes para o fluxo handler → search → completion"
- "Adicione cobertura de integração para o query endpoint"
- "Teste o comportamento end-to-end do módulo de busca"

**NÃO use esta skill para:**
- Testes unitários de funções isoladas (ex: testar apenas `validator.ts`) → usar `testing-patterns.md`
- Testes e2e com chamadas reais ao Azure → consultar `/docs/runbooks/`

## Dependências (ler antes de usar esta skill)

Esta skill pressupõe que o agente conhece:
1. `skills/foundation/typescript-conventions.md` — tipagem, imports, naming
2. `skills/foundation/error-handling.md` — como erros são estruturados no projeto
3. `skills/domain/testing-patterns.md` — padrões de nomenclatura, msw, fixtures

## Contexto do projeto

Os testes de integração do NovaTech Assistant cobrem o fluxo:

```
POST /api/query
    ↓
handler.ts           ← ponto de entrada da Azure Function
    ↓
validator.ts         ← validação Zod do input
    ↓
search.ts            ← chamada ao Azure AI Search (mockada com msw)
    ↓
prompt-builder.ts    ← monta prompt com chunks + system prompt
    ↓
completion.ts        ← chamada ao Azure OpenAI (mockada com msw)
    ↓
response-builder.ts  ← monta resposta final com source_document
```

Testes de integração ficam em `/tests/integration/`. Fixtures ficam em `/tests/fixtures/`.

## Template base

```typescript
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { setupServer } from 'msw/node';
import { handlers } from '@/tests/mocks/handlers';
import { queryFixtures } from '@/tests/fixtures/queries';
import { chunkFixtures } from '@/tests/fixtures/chunks';
import { expectedResponseFixtures } from '@/tests/fixtures/expected-responses';
import { handler } from '@/src/functions/[MODULO]/handler';

// [SUBSTITUA: nome do módulo sendo testado]
const MODULE_NAME = '[NomeDoModulo]';

const server = setupServer();

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterAll(() => server.close());
beforeEach(() => server.resetHandlers());

describe(MODULE_NAME, () => {

  describe('Happy path', () => {
    it('should [COMPORTAMENTO ESPERADO] when [CONDIÇÃO DO HAPPY PATH]', async () => {
      // Arrange
      const mockChunks = chunkFixtures.[FIXTURE_RELEVANTE]();
      server.use(
        handlers.azureSearch.returnsChunks(mockChunks),
        handlers.azureOpenAI.returnsCompletion('[COMPLETION ESPERADA]'),
      );
      const request = queryFixtures.[PERGUNTA_RELEVANTE]();

      // Act
      const result = await handler(request);

      // Assert
      expect(result.statusCode).toBe(200);
      expect(result.body.source_document).toBe('[DOCUMENTO ESPERADO, ex: SLA-2024, seção 2]');
      expect(result.body.answer).toContain('[TRECHO ESPERADO NA RESPOSTA]');
      expect(result.body.low_confidence_warning).toBe(false);
    });
  });

  describe('Edge cases', () => {
    it('should [COMPORTAMENTO DE FALLBACK] when [CONDIÇÃO DE EDGE CASE]', async () => {
      // Arrange
      server.use(handlers.azureSearch.[HANDLER_EDGE_CASE]());
      const request = queryFixtures.[PERGUNTA_EDGE_CASE]();

      // Act
      const result = await handler(request);

      // Assert
      expect(result.statusCode).toBe([STATUS_CODE]);
      expect(result.body.[CAMPO]).toBe([VALOR_ESPERADO]);
    });
  });

});
```

## Exemplo 1 — ✅ DO: Teste bem escrito

```typescript
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { setupServer } from 'msw/node';
import { handlers } from '@/tests/mocks/handlers';
import { queryFixtures } from '@/tests/fixtures/queries';
import { chunkFixtures } from '@/tests/fixtures/chunks';
import { handler } from '@/src/functions/query/handler';

const server = setupServer();

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterAll(() => server.close());
beforeEach(() => server.resetHandlers());

describe('QueryHandler', () => {

  describe('when dangerous cargo return is queried', () => {
    it('should return explicit denial with escalation guidance when cargo class is ANTT 1-6', async () => {
      // Arrange
      const mockChunks = chunkFixtures.dangerousCargoReturnPolicy(); // chunks POL-001-A e POL-001-B
      server.use(
        handlers.azureSearch.returnsChunks(mockChunks),
        handlers.azureOpenAI.returnsCompletion(
          'Cargas perigosas classificadas nas classes 1 a 6 da ANTT não são elegíveis ' +
          'para devolução pelo processo padrão. Entre em contato com Gestão de Riscos pelo ramal 4500.'
        ),
      );
      const request = queryFixtures.dangerousCargoReturnQuestion(); // "Posso devolver líquidos inflamáveis (classe 3 ANTT)?"

      // Act
      const result = await handler(request);

      // Assert
      expect(result.statusCode).toBe(200);
      expect(result.body.answer).toMatch(/não (é|são) elegív/i);
      expect(result.body.answer).toContain('ramal 4500');
      expect(result.body.source_document).toBe('POL-001, seção 3.2');
      expect(result.body.low_confidence_warning).toBe(false);
    });

    it('should return source_document from formal policy, not FAQ, when both are retrieved', async () => {
      // Arrange — simular retrieval de POL-001-B (formal) + FAQ-03 (informal, conflitante)
      const mixedChunks = chunkFixtures.dangerousCargoWithFaqContamination();
      server.use(
        handlers.azureSearch.returnsChunks(mixedChunks),
        handlers.azureOpenAI.returnsCompletion(
          'Conforme POL-001 seção 3.2, cargas perigosas não são elegíveis para devolução padrão.'
        ),
      );
      const request = queryFixtures.dangerousCargoReturnQuestion();

      // Act
      const result = await handler(request);

      // Assert
      expect(result.body.source_document).toMatch(/POL-001/);
      expect(result.body.source_document).not.toMatch(/FAQ/);
    });
  });

  describe('when no matching document is found', () => {
    it('should return standard not-found message and null source_document when search returns empty', async () => {
      // Arrange
      server.use(handlers.azureSearch.returnsEmptyResult());
      const request = queryFixtures.unknownTopicQuestion(); // "Qual a cotação do dólar hoje?"

      // Act
      const result = await handler(request);

      // Assert
      expect(result.statusCode).toBe(200);
      expect(result.body.answer).toMatch(/não encontr/i);
      expect(result.body.source_document).toBeNull();
      expect(result.body.low_confidence_warning).toBe(true);
    });
  });

});
```

## Exemplo 2 — ❌ DON'T: Teste com problemas comuns de IA

```typescript
// PROBLEMAS IDENTIFICADOS (não fazer isso):

// ❌ 1 — Sem describe aninhado, nome vago
test('query funciona com carga perigosa', async () => {

  // ❌ 2 — Dados hardcoded inline, não usa fixtures
  const req = { body: '{"question": "posso devolver carga perigosa?"}' };

  // ❌ 3 — Sem mock de dependências — vai chamar Azure de verdade (ou falhar por falta de env)
  const result = await handler(req);

  // ❌ 4 — Assertion vaga — passa mesmo se o sistema retornar qualquer coisa
  expect(result).toBeDefined();
  expect(result.body).not.toBeNull();

  // ❌ 5 — Não verifica source_document (campo obrigatório)
  // ❌ 6 — Não verifica se a negativa está presente na resposta
  // ❌ 7 — Não verifica se o texto sobre carga perigosa está correto
});

// ❌ 8 — Teste que depende de outro (sem beforeEach resetHandlers)
// Se o teste anterior registrou um handler diferente, este teste vai usar o estado errado.
test('query retorna SLA correto', async () => {
  // Não tem Arrange — depende do estado deixado pelo teste anterior
  const result = await handler(queryFixtures.goldClientSLAQuestion());
  expect(result.statusCode).toBe(200);
});
```

## Anti-padrões específicos de testes gerados por IA

Os LLMs tendem a gerar os seguintes erros ao escrever testes de integração para este projeto.
O agente DEVE evitá-los:

| Anti-padrão | Por que acontece | Como corrigir |
|-------------|-----------------|---------------|
| `expect(result).toBeDefined()` como assertion principal | LLM prioriza completar o teste rapidamente | Sempre verificar campos concretos: `statusCode`, `source_document`, `answer` |
| Dados hardcoded: `'{"question": "test"}'` | LLM usa placeholder sem domínio | Importar e usar factories de `/tests/fixtures/` |
| Sem mock do Azure AI Search | LLM não sabe que o projeto usa msw | Sempre configurar `server.use(handlers.azureSearch.*)` antes do Act |
| Nome do teste genérico: `'should work'` | LLM usa template mínimo | Nome deve descrever: módulo + comportamento + condição |
| Um único `it` testando happy path e edge case juntos | LLM tenta ser eficiente | Separar em blocos `describe` e `it` individuais |
| `console.log` para debug | LLM replica hábitos comuns | Usar `logger` mockado ou `vi.spyOn(logger, 'info')` |
| Não chamar `server.resetHandlers()` | LLM não considera estado compartilhado | Sempre incluir `beforeEach(() => server.resetHandlers())` |
| Verificar apenas `statusCode`, ignorar `source_document` | LLM não conhece campos obrigatórios do domínio | Sempre verificar `source_document` em testes do query endpoint |

## Regras obrigatórias (checklist antes de commitar)

- [ ] Arquivo está em `/tests/integration/`
- [ ] Usa `describe`/`it` com padrão `'should [comportamento] when [condição]'`
- [ ] Cada `it` testa exatamente um comportamento
- [ ] Todo handler HTTP externo está mockado com msw (`server.use(handlers.*)`)
- [ ] `beforeEach(() => server.resetHandlers())` presente
- [ ] `beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))` presente
- [ ] Nenhum dado hardcoded inline — usar factories de fixtures
- [ ] Assertions verificam: `statusCode`, `source_document`, conteúdo de `answer`
- [ ] Nenhum `toBeDefined()` ou `toBeTruthy()` como assertion final ou única
- [ ] `console.log` ausente no código de teste
```

---

## Parte 2 — Checklist de Revisão de Testes (Claude Cowork)

> **Objetivo:** Verificável em menos de 2 minutos por teste.
> **Uso:** QA aplica este checklist em cada teste gerado por IA antes do merge.

---

### Checklist de Revisão de Teste — NovaTech Assistant

**Teste sendo revisado:** `_________________________________`
**Revisor:** `_____________________`
**Data:** `____________`

---

#### Bloco A — Nomenclatura (30 segundos)

| # | Verificação | ✅ OK | ❌ Falha |
|---|------------|-------|---------|
| A1 | O teste usa `describe('NomeDoModulo', ...)` com nome do módulo real (ex: `QueryHandler`, `FeedbackHandler`) | | |
| A2 | O `it` segue o padrão `'should [comportamento] when [condição]'` — sem palavras como "works", "correctly", "test" | | |
| A3 | Ao ler apenas o nome do `it`, é possível entender o que falhou sem abrir o arquivo | | |

**Se qualquer item de A falhar → REPROVAR. Pedir renomeação antes de continuar a revisão.**

---

#### Bloco B — Estrutura (30 segundos)

| # | Verificação | ✅ OK | ❌ Falha |
|---|------------|-------|---------|
| B1 | Seções `// Arrange`, `// Act`, `// Assert` estão explicitamente presentes no código | | |
| B2 | `beforeAll(() => server.listen(...))` e `afterAll(() => server.close())` presentes no arquivo | | |
| B3 | `beforeEach(() => server.resetHandlers())` presente — garante isolamento entre testes | | |
| B4 | Cada `it` testa exatamente um comportamento (sem múltiplos cenários dentro de um único `it`) | | |

---

#### Bloco C — Mocks e Dados (30 segundos)

| # | Verificação | ✅ OK | ❌ Falha |
|---|------------|-------|---------|
| C1 | Nenhuma chamada real a Azure AI Search, Azure OpenAI ou qualquer URL externa — tudo mockado com msw | | |
| C2 | Dados de entrada vêm de factories (`queryFixtures.*()`) — sem strings JSON hardcoded no corpo do teste | | |
| C3 | Chunks de contexto vêm de `chunkFixtures.*()` — representam documentos reais da NovaTech (POL-001, SLA-2024, PROC-042) | | |

---

#### Bloco D — Assertions (30 segundos)

| # | Verificação | ✅ OK | ❌ Falha |
|---|------------|-------|---------|
| D1 | `statusCode` verificado com valor exato (`toBe(200)`, `toBe(400)`) | | |
| D2 | Campo `source_document` verificado — com valor esperado, ou `toBeNull()` quando ausente é comportamento correto | | |
| D3 | Conteúdo de `answer` verificado com `toContain(...)` ou `toMatch(...)` — não apenas `toBeDefined()` | | |
| D4 | Nenhuma assertion final do tipo `toBeDefined()`, `toBeTruthy()`, `not.toBeNull()` sem verificação de valor | | |

---

#### Resultado

| Blocos aprovados | Decisão |
|-----------------|---------|
| A + B + C + D (todos) | ✅ **Aprovado** |
| Qualquer falha em A | ❌ **Reprovado** — renomear e resubmeter |
| Qualquer falha em B, C ou D | ⚠️ **Aprovado condicionalmente** — corrigir antes do merge |

**Observações do revisor:**

```
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________
```

---

> **Nota de uso:** Este checklist cobre testes gerados por IA. Para testes escritos manualmente,
> aplicar os mesmos critérios — o padrão é o mesmo independente da origem.
