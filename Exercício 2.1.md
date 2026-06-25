## 1 - Testing Standards - AGENTS.md

### Framework e ferramentas

- Framework de testes: **Vitest** (`vitest`). NÃO usar Jest, Mocha ou qualquer outro.
- Mocking de HTTP externo: **msw** (Mock Service Worker). NÃO fazer chamadas reais a Azure AI Search, Azure OpenAI ou qualquer API externa.
- Factories de dados: funções em `/tests/fixtures/` (ver convenções de fixtures abaixo).
- Coverage mínimo: **80% de linhas**. CI rejeita PRs abaixo desse threshold.

### Nomenclatura

Todo teste DEVE seguir o padrão:

```typescript
describe('<NomeDoModulo>', () => {
  it('should <comportamento esperado> when <condição>', async () => { ... });
});
```

Exemplos válidos:
- `it('should return source_document field when match is found')`
- `it('should return 404 when question is empty string')`
- `it('should return low-confidence warning when no chunk exceeds threshold')`

Exemplos inválidos (PROIBIDOS):
- `test('query endpoint works')`
- `it('should work correctly')`
- `it('tests the handler')`

### Estrutura obrigatória: Arrange / Act / Assert

Todo teste DEVE ter as três seções, com comentários explícitos:

```typescript
it('should return source_document field when match is found', async () => {
  // Arrange
  const mockChunks = chunkFixtures.singleMatchSLA();
  server.use(handlers.azureSearch.returnsChunks(mockChunks));

  // Act
  const result = await handler(queryFixtures.goldClientSLAQuestion());

  // Assert
  expect(result.statusCode).toBe(200);
  expect(result.body.source_document).toBe('SLA-2024, seção 2');
});
```

### Assertions: regras prescritivas

O agente DEVE:
- Usar assertions específicas ao valor esperado: `toBe('SLA-2024, seção 2')`, `toEqual({ ... })`, `toHaveLength(5)`.
- Verificar o campo `source_document` em todo teste que envolva resposta do assistente.
- Verificar o status HTTP exato (`toBe(200)`, `toBe(400)`, `toBe(500)`).

O agente NÃO DEVE:
- Usar `toBeDefined()` ou `toBeTruthy()` como assertion final ou única.
- Usar `expect(result).not.toBeNull()` como substituto de verificação de conteúdo.
- Omitir verificação de campos obrigatórios da resposta (ex: `source_document`).

### Mocking: padrão obrigatório

**Para chamadas HTTP externas** (Azure AI Search, Azure OpenAI): usar `msw`.

```typescript
// No arquivo de setup do teste ou no describe block:
import { server } from '@/tests/mocks/server';
import { handlers } from '@/tests/mocks/handlers';

beforeEach(() => server.resetHandlers());

it('should handle Azure AI Search timeout', async () => {
  // Arrange
  server.use(handlers.azureSearch.timesOut());
  // ...
});
```

**Para dados de teste**: usar factories em `/tests/fixtures/`, nunca dados hardcoded inline.

```typescript
// CORRETO
const question = queryFixtures.dangerousCargoReturnQuestion();
const chunks = chunkFixtures.policitaDevolucaoPol001B();

// PROIBIDO
const question = { body: '{"question": "posso devolver carga perigosa?"}' };
const chunks = [{ content: 'chunk hardcoded aqui' }];
```

### Fixtures: convenções

Arquivos de fixtures em `/tests/fixtures/`:
- `chunks.ts` — chunks simulados do pipeline de RAG (derivados do Anexo B do projeto).
- `queries.ts` — perguntas realistas do domínio de logística NovaTech.
- `expected-responses.ts` — respostas esperadas do assistente, com campos completos.

Toda fixture DEVE ser uma função (não constante), para evitar mutação entre testes:

```typescript
// CORRETO
export const goldClientSLAQuestion = () => ({ body: JSON.stringify({ question: 'Qual o SLA do cliente Gold?' }) });

// PROIBIDO
export const goldClientSLAQuestion = { body: '...' }; // objeto compartilhado — pode ser mutado
```

### O que todo teste NÃO DEVE fazer

- Acessar serviços reais (Azure AI Search, Azure OpenAI, Azure DevOps).
- Depender da ordem de execução (cada `it` DEVE ser independente).
- Usar `console.log` ou `console.error` — usar o logger mockado (`logger.ts`).
- Testar mais de um comportamento por `it` — dividir em testes separados.
- Usar `setTimeout` real — mockar timers com `vi.useFakeTimers()`.

### Categorias de teste por diretório

| Diretório | O que testa | Usa chamadas externas? |
|-----------|------------|----------------------|
| `tests/unit/` | Funções isoladas, transformações, validações | Não (mocks para tudo) |
| `tests/integration/` | Fluxo entre módulos internos (handler → service → search) | Não (msw para APIs) |
| `tests/e2e/` | Fluxo completo end-to-end | Sim (ambiente staging) — usar com cautela, consome tokens |

Testes de integração cobrem o fluxo: `handler.ts` → `search.ts` → `completion.ts` → `response-builder.ts`.

---

## 2 - Teste Reescrito

```typescript
import { describe, it, expect, beforeEach } from 'vitest';
import { server } from '@/tests/mocks/server';
import { handlers } from '@/tests/mocks/handlers';
import { queryFixtures } from '@/tests/fixtures/queries';
import { chunkFixtures } from '@/tests/fixtures/chunks';
import { handler } from '@/src/functions/query/handler';

describe('QueryHandler', () => {
  beforeEach(() => server.resetHandlers());

  it('should return 200 with source_document field when Azure AI Search returns matching chunks', async () => {
    // Arrange
    const mockChunks = chunkFixtures.slaGoldClientChunks();
    server.use(handlers.azureSearch.returnsChunks(mockChunks));
    server.use(handlers.azureOpenAI.returnsCompletion('O SLA de resolução para clientes Gold é de 24 horas úteis.'));
    const request = queryFixtures.goldClientSLAQuestion();

    // Act
    const result = await handler(request);

    // Assert
    expect(result.statusCode).toBe(200);
    expect(result.body.answer).toContain('24 horas');
    expect(result.body.source_document).toBe('SLA-2024, seção 2');
    expect(result.body.confidence).toBeGreaterThan(0);
  });

  it('should return 400 when question field is missing from request body', async () => {
    // Arrange
    const request = queryFixtures.missingQuestionField();

    // Act
    const result = await handler(request);

    // Assert
    expect(result.statusCode).toBe(400);
    expect(result.body.error).toMatch(/question.*required/i);
  });

  it('should return not-found message when Azure AI Search returns no matching chunks', async () => {
    // Arrange
    server.use(handlers.azureSearch.returnsEmptyResult());
    const request = queryFixtures.unknownTopicQuestion();

    // Act
    const result = await handler(request);

    // Assert
    expect(result.statusCode).toBe(200);
    expect(result.body.answer).toContain('não encontrei informação');
    expect(result.body.source_document).toBeNull();
  });
});
```

**Problemas identificados:**

| Problema | Por quê é ruim |
|----------|----------------|
| Nome vago: `'query endpoint works'` | Não descreve o comportamento verificado — impossível saber o que falhou ao ler o relatório de CI |
| Não usa `describe` | Viola o padrão `describe/it` — dificulta agrupamento e leitura do relatório |
| Dado hardcoded inline: `'{"question": "test"}'` | `"test"` não é uma pergunta do domínio — não exercita lógica real; dados devem vir de fixtures |
| `expect(result).toBeDefined()` | Passa se `result = undefined` for excluído — não verifica nada útil sobre o comportamento |
| Sem Arrange/Act/Assert | Mistura setup e assertion numa só linha — dificulta manutenção |
| Sem mock de dependências externas | Se Azure AI Search não estiver disponível, o teste falha por razão errada |

**Melhorias explicadas:**

| Melhoria | Explicação |
|----------|-----------|
| `describe('QueryHandler', ...)` + `it('should ... when ...')` | Nome do módulo + comportamento + condição — relatório de CI é legível |
| `beforeEach(() => server.resetHandlers())` | Garante isolamento entre testes — sem estado compartilhado |
| Fixtures: `chunkFixtures.slaGoldClientChunks()` | Dados realistas do domínio NovaTech, reutilizáveis, sem hardcode |
| `server.use(handlers.azureSearch.returnsChunks(...))` | msw intercepta HTTP — sem chamada real ao Azure |
| Seções `// Arrange / // Act / // Assert` | Estrutura explícita — fácil de manter e auditar |
| `expect(result.body.source_document).toBe('SLA-2024, seção 2')` | Verifica campo obrigatório com valor específico |
| 3 testes separados (happy path, input inválido, sem resultado) | Cada `it` testa exatamente um comportamento |

---

## 3 - Critérios de Review de código de Testes Gerados por IA

Para um teste gerado por IA ser aprovado no code review de QA, DEVE atender **todos os 3 critérios**:

### Critério 1 — Nomenclatura descreve falha sem ler o código

O nome do `it` deve ser suficientemente específico para que, ao ver `FAIL: QueryHandler > should return source_document field when match is found`, qualquer membro do time entenda o que quebrou sem abrir o arquivo.

**Verificação:** Leia apenas o nome do teste. Você consegue identificar (a) qual módulo falhou, (b) qual comportamento falhou, (c) em qual condição? Se qualquer um dos três for "talvez", o nome está ruim.

**Reprovação imediata se:** nome contém `works`, `correctly`, `properly`, `test`, ou é genérico como `should handle request`.

---

### Critério 2 — Assertions verificam campos obrigatórios com valores concretos

Todo teste que envolva resposta do assistente DEVE verificar:
- `statusCode` com valor exato (`toBe(200)`, não `toBeDefined()`).
- `source_document` presente e com valor esperado (ou `toBeNull()` quando ausente é o comportamento correto).
- Campo `answer` com conteúdo que confirme o comportamento — `toContain('texto esperado')` ou `toEqual({...})`.

**Verificação:** Troque o `expect` final por `expect(undefined).toBeDefined()`. Se o teste ainda passar, a assertion não serve para nada.

**Reprovação imediata se:** qualquer `toBeDefined()`, `toBeTruthy()`, ou `not.toBeNull()` é a única ou principal assertion.

---

### Critério 3 — Zero dependências externas reais

Nenhum teste nos diretórios `unit/` ou `integration/` pode fazer chamada real a Azure AI Search, Azure OpenAI, ou qualquer API externa. Toda dependência externa DEVE estar mockada com msw ou `vi.mock()`.

**Verificação:** Desconecte a máquina da internet e rode `vitest run`. Todos os testes de `unit/` e `integration/` devem passar. Se algum falhar por timeout ou connection refused, existe dependência real não mockada.

**Reprovação imediata se:** o teste usa URLs reais de Azure (`.azure.com`, `.openai.com`) sem msw interceptando, ou se `process.env.AZURE_*` é lido diretamente no corpo do teste.
