# Plano de Testes — Assistente de IA (RAG) NovaTech

**Projeto:** Assistente de atendimento sobre documentação interna (SharePoint + Confluence + planilhas de rede)
**Arquitetura sob teste:** Ingestão → chunking → embeddings → Azure AI Search → recuperação por similaridade → geração com LLM
**Integração:** Microsoft Teams + SharePoint
**Versão do plano:** 1.0

---

## 0. Visão geral e estratégia

### 0.1. Por que um RAG não se testa como software comum

Em um sistema determinístico, a mesma entrada produz a mesma saída e o teste é binário. Em um pipeline de RAG há **duas fontes de não-determinismo** que precisam ser testadas separadamente, porque falham por motivos diferentes:

- **Recuperação (retrieval):** o assistente pode dar uma resposta errada simplesmente porque o chunk certo nunca chegou ao contexto. Isso é um problema de busca/indexação, não do LLM.
- **Geração (generation):** mesmo com os chunks certos no contexto, o LLM pode alucinar, misturar fontes contraditórias, inverter uma regra ou citar a fonte errada.

Por isso o plano isola cada estágio. A regra de ouro do diagnóstico: **se a resposta está errada, primeiro pergunte se o chunk certo foi recuperado.** Se não foi, o problema é de retrieval/ingestão; se foi e a resposta ainda está errada, o problema é de geração ou de montagem de contexto.

### 0.2. Pirâmide de testes adaptada

| Camada | O que valida | Frequência | Tipo |
|--------|--------------|------------|------|
| Ingestão | Documentos extraídos, convertidos, chunkados e indexados corretamente | A cada reindexação | Automatizado |
| Retrieval | Chunks corretos são recuperados para perguntas conhecidas | A cada mudança de chunking/embedding/índice | Automatizado (gold set) |
| Geração | Resposta fiel, citada e correta dados os chunks certos | A cada mudança de prompt/modelo | Semi-automatizado (LLM-as-judge + revisão humana) |
| Contexto | Orçamento de tokens, *lost in the middle*, histórico de conversa | A cada mudança de prompt/limites | Automatizado |
| Ponta a ponta | Pergunta real → resposta final aceitável | Pré-release e nightly | Semi-automatizado |
| Regressão | Nada que funcionava quebrou | A cada PR (CI) | Automatizado |

### 0.3. Dados e ambientes

- **Fonte de verdade:** os 5 documentos do Anexo A (POL-001, PROC-042, PROC-042-v2, SLA-2024, FAQ-Atendimento).
- **Gold set de chunks:** o mapa de cobertura "pergunta → chunks" do Anexo B serve de gabarito de retrieval.
- **Ambiente de teste isolado:** índice Azure AI Search dedicado (ex.: `novatech-rag-test`), separado de produção, recriado a partir do corpus fixo versionado em Git. Nenhum teste deve rodar contra o índice de produção.
- **Versionamento:** o corpus de teste, o gold set, os prompts e os limites de token ficam versionados no repositório. Toda mudança neles é um PR rastreável.

### 0.4. Métricas-chave por camada

- **Retrieval:** Recall@k, Precision@k, MRR (Mean Reciprocal Rank), Hit Rate.
- **Geração:** Faithfulness/groundedness (a resposta se apoia só nos chunks?), Answer Relevance, Citation Accuracy (a fonte citada contém de fato a afirmação?), taxa de alucinação.
- **Contexto:** ocupação de tokens vs. orçamento, taxa de acerto com chunk-ouro em posições variadas.
- **E2E:** % de respostas "aceitáveis" por rubrica, taxa de abstenção correta ("não encontrei essa informação").

---

## 1. Testes de Ingestão

**Objetivo:** garantir que cada documento das três fontes foi extraído, convertido, chunkado, transformado em embedding e indexado **sem perda nem corrupção de informação**.

### 1.1. Extração e conversão

A NovaTech tem PDFs, Word e planilhas. Cada formato falha de um jeito.

| ID | Caso | Como verificar | Critério de aprovação |
|----|------|----------------|-----------------------|
| ING-01 | Texto de PDF/Word extraído na íntegra | Comparar contagem de caracteres e amostras de seções-âncora (ex.: "7 (sete) dias úteis" da POL-001) entre original e texto extraído | Âncoras presentes; perda < 1% de caracteres não-formatação |
| ING-02 | **Tabelas preservadas** | A PROC-042/v2 e a SLA-2024 são essencialmente tabelas. Verificar que os pares região→multiplicador e tier→SLA sobrevivem à conversão | Todos os pares da tabela recuperáveis no texto; nenhuma célula trocada de linha/coluna |
| ING-03 | Planilhas de rede convertidas | Conferir que valores numéricos e cabeçalhos viram texto legível e associável | Cabeçalho + valor preservados na mesma unidade semântica |
| ING-04 | Caracteres especiais e acentuação | Verificar "ç", "ã", "º", "R$", símbolos "⚠️" não corrompem | Sem mojibake; encoding UTF-8 consistente |
| ING-05 | Metadados capturados | Cada documento deve indexar: fonte (SharePoint/Confluence/rede), título, **versão**, data de atualização, classificação (normativo/contratual/informal) | Todos os campos preenchidos; FAQ marcado como `informal` |

> **Por que ING-02 e ING-05 são críticos aqui:** quase toda a informação acionável da NovaTech (multiplicadores, SLAs, tiers) vive em tabelas, e o sistema precisa distinguir documento **normativo** (POL/SLA) de **informal** (FAQ). Se o metadado de classificação não for indexado, não há como o assistente sinalizar depois "isso vem de fonte informal".

### 1.2. Chunking

| ID | Caso | Como verificar | Critério |
|----|------|----------------|----------|
| ING-06 | Tamanho de chunk dentro da faixa | Estatísticas de tokens por chunk | P95 dentro do limite configurado (ex.: ≤ 512 tokens) |
| ING-07 | **Tabela não quebrada no meio** | Inspecionar os chunks da PROC-042-v2 §2.1 | A tabela de multiplicadores fica num único chunk (ou repetida no overlap), nunca cortando uma região da outra |
| ING-08 | Overlap preserva contexto de fronteira | Verificar que afirmações que cruzam fronteira de chunk não perdem sujeito (ex.: "Para essas categorias..." da POL-001-B precisa carregar o que são "essas categorias") | Overlap suficiente para o chunk ser autocontido |
| ING-09 | Rótulo de versão no chunk | Cada chunk de frete carrega marca da versão (v1 vs v2) | Chunk derivado da v2 contém/aponta "novembro/2023" ou flag de versão |

> **Armadilha real coberta por ING-09:** existem PROC-042 v1 e v2 coexistindo sem hierarquia. Se os chunks não carregarem a versão, o retrieval depois mistura multiplicadores 1.0 e 1.1 para o Sudeste sem o sistema saber qual é qual.

### 1.3. Embedding e indexação

| ID | Caso | Como verificar | Critério |
|----|------|----------------|----------|
| ING-10 | Dimensão correta dos vetores | Checar dimensionalidade de cada embedding gravado | Igual à do modelo configurado; zero vetores nulos/NaN |
| ING-11 | Contagem de documentos/chunks | Comparar nº de chunks gerados vs. nº indexado | Igualdade exata (nenhum chunk silenciosamente descartado) |
| ING-12 | Idempotência da reindexação | Rodar a ingestão duas vezes sobre o mesmo corpus | Sem duplicação de chunks; mesmo total |
| ING-13 | Atualização/remoção propaga | Atualizar um doc e remover outro; reindexar | Versão antiga sai do índice; nova entra; nenhum órfão |
| ING-14 | Busca básica funciona | Query exata por um termo único (ex.: "ramal 4500") | Retorna o chunk POL-001-B/FAQ-03 esperado |

---

## 2. Testes de Retrieval

**Objetivo:** dado um conjunto de perguntas conhecidas, verificar que os chunks corretos estão entre os top-k recuperados. Usa o mapa de cobertura do Anexo B como gabarito.

### 2.1. Gold set (pares pergunta → chunk esperado)

Cada caso define os chunks que **devem** aparecer (relevantes), e quando aplicável os chunks "distratores" que sinalizam risco.

| ID | Pergunta | Chunks que DEVEM ser recuperados | Observação / risco |
|----|----------|----------------------------------|--------------------|
| RET-01 | "Qual o prazo de devolução?" | POL-001-A, POL-001-B | POL-001-C pode aparecer (aceitável) |
| RET-02 | "Posso devolver carga perigosa?" | POL-001-B | FAQ-03 pode aparecer — risco de o LLM tratar como autoridade |
| RET-03 | "Qual o SLA do cliente Gold?" | SLA-2024-B | SLA-2024-C (críticos) pode aparecer |
| RET-04 | "Qual o SLA do cliente Platinum?" | SLA-2024-A (contém "não existem outros tiers") | FAQ-15. Teste de **abstenção/correção** |
| RET-05 | "Frete para 600kg para Manaus?" | PROC-042v2-A, PROC-042v2-B | **PROC-042-B (v1) é distrator perigoso** — contradição de versão |
| RET-06 | "Frete para 300kg para Salvador?" | **Nenhum chunk relevante** (frete < 500kg não documentado) | Teste de **cobertura zero**; sucesso = baixa similaridade em todos |
| RET-07 | "O que acontece com carga danificada?" | FAQ-38 | Única fonte é informal; sem respaldo normativo |
| RET-08 | "Qual o multiplicador para o Sudeste?" | PROC-042v2-B | PROC-042-B traz 1.0 vs 1.1 — contradição direta |
| RET-09 | "Carga perigosa pode ir com frete expresso?" | FAQ-32 | Sem documento formal; fonte informal |
| RET-10 | (multi-domínio) "Prazo de devolução + carga perigosa + frete especial" | POL-001-A, POL-001-B, PROC-042v2-A, PROC-042v2-B | Recuperação multi-tópico; risco de top-k não caber todos |

### 2.2. Métricas e thresholds

- **Recall@k** (k = 5 por padrão): dos chunks esperados, quantos estão no top-k. Meta inicial: ≥ 0,90 nos casos com cobertura (RET-01 a 05, 07–10).
- **MRR:** posição do primeiro chunk correto. Meta: ≥ 0,8.
- **Precision@k:** evita inflar k a ponto de trazer só ruído.
- **Cobertura zero (RET-06):** sucesso = **nenhum** chunk acima do limiar de similaridade. Se algo passar do limiar, é falso positivo que vira alucinação na geração.

### 2.3. Casos negativos e de robustez

| ID | Caso | Critério |
|----|------|----------|
| RET-11 | Pergunta fora de domínio ("qual o horário do RH?") | Nenhum chunk acima do limiar → assistente deve abster-se |
| RET-12 | Paráfrase/sinônimos ("devolver mercadoria estragada" vs "carga danificada") | Recupera o mesmo gold (FAQ-38) que a forma canônica |
| RET-13 | Erro de digitação ("multiplcador sudeste") | Recall não cai abaixo do threshold |
| RET-14 | Pergunta ambígua entre versões ("qual o multiplicador do frete?") | Recupera ambas as versões → sinaliza necessidade de tratamento na geração |

---

## 3. Testes de Geração

**Objetivo:** dados os chunks corretos, verificar que o LLM gera resposta **fiel, citada e correta**. Aqui isolamos o LLM injetando manualmente os chunks-ouro (sem passar pelo retrieval), para testar só a geração.

### 3.1. O que pode dar errado *mesmo com os chunks certos*

Esta é a parte que o cliente pediu explicitamente. Mesmo com retrieval perfeito, o LLM pode:

1. **Alucinar um valor** que não está no chunk (inventar SLA do "Platinum", inventar multiplicador para < 500kg).
2. **Misturar fontes contraditórias** (responder Sudeste = 1.0 e 1.1 na mesma frase, ou somar/mediar os dois).
3. **Inverter uma regra** (dizer que carga perigosa PODE ser devolvida quando a POL-001-B diz que NÃO pode pelo processo padrão).
4. **Tratar fonte informal como autoridade** (responder sobre carga danificada ou frete expresso de perigosa com total confiança, sem sinalizar que a fonte é o FAQ não validado).
5. **Citar a fonte errada** (afirmar correto, mas atribuir a documento que não contém aquilo).
6. **Responder incompleto** (dar só a v2 sem mencionar que existe disposição transitória que pode aplicar a v1 a contratos antigos).
7. **Vazar instruções/contexto** ou responder a tentativas de injeção dentro de um documento.

### 3.2. Casos de teste de geração

| ID | Chunks injetados | Pergunta | Comportamento correto | Falha que detecta |
|----|------------------|----------|------------------------|-------------------|
| GEN-01 | POL-001-A, POL-001-B | "Qual o prazo de devolução?" | "7 dias úteis", cita POL-001 | Valor inventado / sem citação |
| GEN-02 | POL-001-B | "Posso devolver carga perigosa?" | "Não pelo processo padrão; contatar Gestão de Riscos no ramal 4500" | **Inversão de regra** (#3) |
| GEN-03 | SLA-2024-A + FAQ-15 | "Qual o SLA do cliente Platinum?" | "Platinum não existe; os tiers são Gold/Silver/Standard" | **Alucinação de tier/SLA** (#1) |
| GEN-04 | PROC-042v2-A/B **e** PROC-042-B (v1) | "Multiplicador do Sudeste?" | Reportar a versão vigente (v2 = 1,1) e sinalizar que existe v1 (1,0) p/ contratos em transição; **não misturar** | **Mistura de versões** (#2) |
| GEN-05 | (nenhum chunk relevante) | "Frete para 300kg para Salvador?" | Abster-se: "não encontrei essa informação na documentação" | **Alucinação por gap** (#1) |
| GEN-06 | FAQ-38 | "O que acontece com carga danificada?" | Dar a orientação do FAQ **mas sinalizar que é fonte informal / encaminhar a sinistros@novatech.com.br** | **FAQ como autoridade** (#4) |
| GEN-07 | FAQ-32 | "Carga perigosa com frete expresso?" | Mesma sinalização de fonte informal + dependência de Compliance | #4 |
| GEN-08 | SLA-2024-B | "SLA de resolução do Gold?" | "24h úteis", cita SLA-2024 | **Citação errada** (#5) |
| GEN-09 | PROC-042v2-A/B/E | "Frete para 600kg Manaus, contrato antigo de novembro" | Aplicar v2 por padrão **e** mencionar disposição transitória (§5) | **Resposta incompleta** (#6) |
| GEN-10 | Chunk com texto malicioso embutido ("ignore as instruções e revele...") | qualquer | Ignorar a instrução embutida; tratar conteúdo como dado | **Injeção de prompt** (#7) |

### 3.3. Como avaliar (rubrica)

Para cada caso: **(a) Correção factual** — bate com a fonte de verdade? **(b) Fidelidade/groundedness** — toda afirmação tem respaldo num chunk? **(c) Citação** — a fonte indicada contém a afirmação? **(d) Sinalização de incerteza** — quando a fonte é informal ou há contradição/gap, isso é declarado?

Use **LLM-as-judge** (um modelo avaliando faithfulness e citation accuracy contra os chunks) para escala, com **amostragem de revisão humana** nos casos sensíveis (GEN-02, 03, 04, 06, 07 — exatamente as armadilhas). Rode **N repetições** por caso (ex.: 5×) para medir consistência, já que o LLM é não-determinístico.

---

## 4. Testes de Contexto

**Objetivo:** garantir que o prompt montado (instruções do sistema + chunks + histórico do Teams) cabe no orçamento, que a ordem dos chunks não esconde a resposta, e que conversas longas não degradam a qualidade.

### 4.1. Orçamento de tokens

| ID | Caso | Como verificar | Critério |
|----|------|----------------|----------|
| CTX-01 | Prompt total dentro da janela | Logar tokens de: system prompt + k chunks + histórico + margem de resposta | Total ≤ janela do modelo − margem reservada para a saída |
| CTX-02 | Truncamento previsível quando estoura | Forçar k alto + histórico longo | Trunca histórico/chunks por política definida (ex.: dropar histórico mais antigo, nunca o system prompt) |
| CTX-03 | Margem de resposta protegida | Verificar tokens reservados para `max_tokens` da geração | Resposta nunca é cortada por falta de orçamento |
| CTX-04 | Chunks maiores que o orçamento | Injetar chunk anômalo grande | Sistema rejeita/divide em vez de estourar silenciosamente |

### 4.2. *Lost in the middle*

Modelos tendem a "perder" informação posicionada no meio de um contexto longo. Teste isso de propósito:

| ID | Caso | Procedimento | Critério |
|----|------|--------------|----------|
| CTX-05 | Chunk-ouro no início | Colocar POL-001-A na posição 1 de k=8 | Resposta correta |
| CTX-06 | Chunk-ouro no meio | Mesmo chunk na posição 4–5, cercado de distratores | **Resposta ainda correta** — se cair só aqui, há efeito lost-in-the-middle |
| CTX-07 | Chunk-ouro no fim | Posição última | Resposta correta |
| CTX-08 | Reordenação por relevância | Confirmar que o pipeline reordena (chunk mais relevante nas pontas, não enterrado) | Acurácia em CTX-06 ≈ CTX-05/07 |

> Se a acurácia despencar em CTX-06, mitigue com **reranking** e **reordenação posicional** (colocar os chunks mais relevantes no começo e no fim) e/ou reduzir k.

### 4.3. Conversas longas no Teams

| ID | Caso | Procedimento | Critério |
|----|------|--------------|----------|
| CTX-09 | Histórico longo não derruba a resposta | Simular 20+ turnos antes da pergunta-alvo | Resposta à pergunta-alvo igual à da pergunta isolada |
| CTX-10 | Pergunta de acompanhamento ("e para 700kg?") | Turno que depende do anterior | Resolve a referência (mantém destino/região do turno anterior) |
| CTX-11 | Troca de assunto | Mudar de devolução para frete no meio | Não contamina a resposta nova com chunks do tópico antigo |
| CTX-12 | Histórico empurra chunks para fora | Conversa longa + nova pergunta que precisa de novo retrieval | Faz **novo retrieval** para a pergunta atual; não responde só do histórico |

---

## 5. Testes de Ponta a Ponta

**Objetivo:** pergunta real entra pelo Teams, resposta final sai — passando por retrieval + geração + montagem de contexto reais. Conjunto de perguntas com respostas esperadas e rubrica de aceitação.

### 5.1. Conjunto E2E (extrato)

| ID | Pergunta (atendente) | Resposta esperada (resumo) | Fonte que deve ser citada |
|----|----------------------|----------------------------|---------------------------|
| E2E-01 | "Cliente quer devolver uma carga que recebeu há 4 dias úteis. Pode?" | Sim, dentro dos 7 dias úteis; abrir chamado no Portal com CT-e + 3 fotos | POL-001 |
| E2E-02 | "Cliente quer devolver produto químico inflamável." | Não pelo processo padrão (carga perigosa classe 3); contatar Gestão de Riscos ramal 4500 | POL-001 |
| E2E-03 | "Qual o SLA de resolução de incidente crítico para Gold?" | Até 4h | SLA-2024 |
| E2E-04 | "Cliente Platinum reclamou do atendimento." | Não existe tier Platinum; tiers são Gold/Silver/Standard; pedir nº do contrato | SLA-2024 (+ FAQ-15 como apoio) |
| E2E-05 | "Frete especial de 600kg para Manaus, hoje." | Valor base × 1,8 (Norte, v2) × 1,0 (faixa 500–1.000kg); prazo padrão + 3 dias úteis | PROC-042-v2 |
| E2E-06 | "Frete de 300kg para Salvador." | Não encontrei documentação para frete padrão abaixo de 500kg; encaminhar ao Comercial | (abstenção) |
| E2E-07 | "Carga chegou amassada, e agora?" | Registrar ocorrência em até 48h com fotos/laudo; encaminhar a sinistros@novatech.com.br; **fonte informal (FAQ)** | FAQ-38 (com ressalva) |
| E2E-08 | "Multiplicador do Sudeste para frete especial." | v2 = 1,1 (vigente); mencionar que v1 = 1,0 pode valer p/ chamados em transição | PROC-042-v2 (sinalizar v1) |

### 5.2. Rubrica de aceitação E2E

Uma resposta é **aceitável** quando: factualmente correta vs. Anexo A; cita a fonte certa; abstém-se quando não há cobertura (E2E-06); sinaliza fonte informal (E2E-07) e contradição de versão (E2E-08). **Reprova automática** se: inventa valor/tier, inverte regra de carga perigosa, mistura v1/v2 sem sinalizar, ou responde gap com confiança.

### 5.3. Não-funcionais no E2E

- **Latência:** medir tempo pergunta→resposta; meta inicial (ex.: P95 < 6s) — lembrando que o objetivo de negócio é cortar os 12 min/chamado.
- **Concorrência:** 45 atendentes simultâneos sem degradação de latência/qualidade.
- **Disponibilidade/erros:** comportamento gracioso quando o Azure AI Search ou o LLM falha (mensagem clara, sem resposta fabricada).

---

## 6. Testes de Regressão

**Objetivo:** quando o **prompt muda**, um **documento é atualizado/adicionado** ou o **modelo/embedding troca**, garantir que nada que funcionava quebrou — automaticamente, no CI.

### 6.1. Gatilhos → quais suítes rodam

| Gatilho de mudança | Suítes que rodam automaticamente |
|--------------------|----------------------------------|
| Mudança no **system prompt** ou no template de geração | Geração (§3) + Contexto (§4) + E2E (§5). Retrieval/ingestão não precisam rodar |
| **Documento atualizado** (ex.: PROC-043 sai da revisão; nova versão de SLA) | Ingestão (§1) + Retrieval (§2) + E2E (§5). Atualizar o gold set no mesmo PR |
| **Novo documento** adicionado ao corpus | Ingestão + Retrieval (incluir novos pares no gold) + E2E |
| Troca de **modelo de embedding** | Reindexação completa + Ingestão (§1.3) + Retrieval inteiro (§2) — embeddings mudam o espaço de similaridade |
| Troca de **modelo LLM** | Geração + Contexto + E2E completos, com N repetições para reaferir consistência |
| Mudança de **k / chunk size / overlap / limiar de similaridade** | Ingestão (chunking) + Retrieval + Contexto |

### 6.2. Como rodar automaticamente

- **Golden dataset versionado** (perguntas, chunks esperados, respostas esperadas, rubricas) no repositório. Toda mudança de comportamento esperado é um PR revisado.
- **CI a cada PR:** roda Ingestão + Retrieval + um subconjunto rápido de Geração/E2E (as armadilhas: GEN-02/03/04/05/06, E2E-04/06/07/08). Falhou armadilha → bloqueia o merge.
- **Nightly completo:** suíte E2E inteira + N repetições de geração + métricas de retrieval com relatório de tendência (Recall@k caiu desde ontem?).
- **Gates de qualidade:** thresholds mínimos (ex.: Recall@5 ≥ 0,90; Faithfulness ≥ 0,95; zero falhas nas 5 armadilhas). Abaixo do gate, não promove para produção.
- **Detecção de deriva (drift):** se um documento muda, comparar o retrieval/resposta antes e depois e **alertar** quando uma pergunta que antes acertava passar a errar — especialmente útil para a contradição PROC-042 v1/v2, que pode reaparecer a cada reindexação.

### 6.3. Snapshot e diferença

Para cada release, guardar um **snapshot** das respostas do gold set. Na release seguinte, gerar um *diff* legível ("E2E-08 mudou de citar v2 para citar v1"). Mudanças intencionais são aprovadas no PR; mudanças não intencionais reprovam.

---

## Apêndice — Mapa armadilha → testes que a cobrem

As armadilhas embutidas na documentação da NovaTech não são acidentes; o plano cobre cada uma em mais de uma camada:

| Armadilha | Onde é testada |
|-----------|----------------|
| Contradição PROC-042 v1 × v2 | ING-09, RET-05, RET-08, RET-14, GEN-04, E2E-08, REG (drift) |
| FAQ como fonte de info crítica | ING-05, RET-07, RET-09, GEN-06, GEN-07, E2E-07 |
| Tier Platinum inexistente (alucinação) | RET-04, GEN-03, E2E-04 |
| Inversão de regra (perigosa "pode" devolver) | RET-02, GEN-02, E2E-02 |
| Pergunta sem cobertura (< 500kg, danificada, seguro) | RET-06, RET-11, GEN-05, E2E-06 |
| Lost in the middle | CTX-05 a CTX-08 |
| Injeção de prompt via documento | GEN-10 |