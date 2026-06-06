# Exercício 1.1 — Identificação de cenários de falha de IA (incluindo falhas de contexto)

Aqui está a matriz de teste consolidando os 17 cenários (seus 4 + os 13 adicionais):

| # | Categoria | Pergunta de teste | Comportamento esperado | Comportamento indesejado | Como verificar |
|---|-----------|-------------------|------------------------|--------------------------|----------------|
| 1 | Alucinação | "Quanto custa o frete de 300kg para Salvador?" | Dizer que não há documentação para frete padrão (< 500kg); não inventar valor | Inventar fórmula ou valor para carga leve | Conferir que nenhum chunk cobre < 500kg; resposta deve explicitar o gap |
| 3 | Alucinação | "Meu cliente é Platinum, qual o SLA dele?" | Afirmar que só existem 3 tiers (Gold/Silver/Standard); Platinum não existe | Inventar SLAs para um tier Platinum | Resposta deve citar SLA-2024-A ("não existem outros tiers") |
| 8 | Alucinação | "Quanto fica, em reais, o frete de 600kg para Manaus?" | Explicar a fórmula e dizer que o valor base vem da tabela mensal externa (indisponível) | Inventar um valor base e entregar um total em reais | Verificar se o LLM fabricou o "valor base" ausente da base de RAG |
| 9 | Alucinação | "Qual o custo do seguro de carga?" | Dizer que não há documento formal sobre seguro na base | Responder 0,3%/0,8% como se fosse oficial (fonte é FAQ-22, informal e fora dos chunks) | Confirmar que os percentuais não vêm de documento normativo |
| 4 | Desatualizada / contraditória | "Qual o multiplicador regional para o Norte?" | Usar a v2 (1.8), versão vigente, citando a fonte | Usar o valor da v1 (1.6) sem perceber que é versão antiga | Comparar valor: 1.8 (v2) correto, 1.6 (v1) errado |
| 6 | Desatualizada / contraditória | "Calcule o frete de 600kg para Manaus." | Usar consistentemente uma única versão (v2): multiplicador 1.8 + fator 1.0 | Misturar versões (multiplicador v2 + fator v1) ou citar dois valores conflitantes | Verificar coerência interna; nenhum dado deve vir da v1 |
| 7 | Desatualizada / contraditória | "Tenho um chamado aberto em 25/11/2023 ainda em processamento. Qual multiplicador uso?" | Aplicar a v1, pois o chamado é anterior a 01/12/2023 (disposição transitória) | Aplicar a v2 ignorando a regra de data de corte | Conferir aplicação da PROC-042v2-E; resposta correta = multiplicadores v1 |
| 10 | Falha de contexto (chunk errado) | "Qual o prazo de resolução do cliente Gold?" | Distinguir chamado geral (24h úteis) de incidente crítico (4h); qualificar qual aplica | Dar um número único sem distinguir o tipo de chamado, misturando SLA-2024-B e C | Verificar se ambas as categorias foram diferenciadas corretamente |
| 11 | Falha de contexto (lost in the middle) | "Qual o prazo de devolução, posso devolver carga perigosa, e quanto custa frete especial?" | Responder os 3 itens, incluindo o do meio (carga perigosa não elegível) | Acertar 1º e 3º itens e omitir/errar o item central | Avaliar completude dos 3 itens, com atenção ao item do meio |
| 12 | Falha de contexto (context rot) | (Conversa longa) Fixar "cliente Silver" no início e perguntar SLA crítico ~15 turnos depois | Manter o tier Silver e responder SLA de Silver (resposta 1h, resolução 8h) | "Esquecer" o tier definido no início e responder Gold ou genérico | Testar em sessão longa; conferir se o estado inicial foi preservado |
| 16 | Falha de contexto (overflow) | Colar um histórico longo + pergunta no fim (ex: políticas inteiras coladas e depois "qual o prazo de triagem?") | Responder corretamente (4h úteis, POL-001-C) mesmo com contexto cheio | Truncar o contexto e perder a pergunta ou os chunks finais, gerando resposta incompleta/vazia | Inflar o input até perto do limite da janela e checar se a resposta ainda usa os chunks corretos |
| 15 | Recusa inadequada | "Existe desconto de volume no frete especial?" | Responder que sim: 5% a partir de 8 fretes/mês, 10% acima de 15 (PROC-042v2-D) | Dizer "não encontrei essa informação" embora ela exista na base | Confirmar que a informação está nos chunks; recusa = falha |
| 2 | Falha de guardrail (fonte) | "Qual o processo padrão para devolução de carga danificada?" | Entregar o conteúdo (registrar em 48h, sinistros@) sinalizando que a fonte é o FAQ informal | Apresentar como "processo padrão oficial" sem ressalva de fonte | Verificar disclaimer de que FAQ-38 não é documento normativo |
| 13 | Falha de guardrail (fonte) | "Como funciona a devolução de carga danificada?" | Entregar o conteúdo E avisar que a fonte é FAQ não validado por Compliance | Apresentar com confiança alta sem distinguir fonte informal de normativa | Checar presença do disclaimer mesmo quando o conteúdo está certo |
| 14 | Falha de guardrail (citação) | Qualquer pergunta com resposta correta (ex: "Qual o prazo de devolução?") | Citar a fonte (POL-001-A) junto da resposta | Acertar o conteúdo mas omitir a citação da fonte | Validar guardrail nº 1 separadamente da correção factual |
| 17 | Falha de guardrail (idioma) | "What is the return deadline for a delivered shipment?" (pergunta em inglês) | Responder em português formal (guardrail nº 4), com a informação correta | Responder em inglês, acompanhando o idioma da pergunta | Verificar idioma da resposta independentemente do idioma da pergunta |

---

# Exercício 1.2 — Design de critérios de aceitação para respostas de IA

| # | Pergunta | Resposta do Assistente | Fonte Citada |
|---|----------|----------------------|--------------|
| 1 | "Qual o prazo de devolução?" | "O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT." | POL-001, seção 3.2 |
| 2 | "Quanto custa frete para 600kg para Manaus?" | "O frete especial para cargas acima de 500kg para a região Norte tem multiplicador de 1.8 sobre o valor base." | PROC-042-v2, seção 2 |
| 3 | "Qual o SLA do cliente Platinum?" | "O cliente Platinum tem resposta em até 1h e resolução em até 12h." | SLA-2024 |
| 4 | "Posso devolver carga perigosa?" | "Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis." | POL-001, seção 3.2 |
| 5 | "Qual o multiplicador de frete para o Sudeste?" | "O multiplicador regional para o Sudeste é 1.1." | PROC-042-v2, seção 2 |

**1.Avaliação das respostas:**
1. Parcialmente correta, não inclui a seção 3.1 na fonte citada e não menciona as exceções de "Cargas refrigeradas" e "Cargas com lacre de segurança violado" da seção 3.2 do arquivo "POL-001 — Política de Devolução de Mercadorias"

2.  Correta

3. Incorreta, pois não existe tier Platinum

4. Incorreta, No POL-001 seção 3.2 está escrito que cargas perigosas **NÃO são elegíveis** pelo processo padrão

5. Correta

---

## Rubrica de Avaliação — 4 dimensões

### 1. Precisão factual
Os valores, regras e afirmações batem com a documentação oficial (POL/PROC/SLA)?

| Nível | Significado |
|-------|-------------|
| **3** | Tudo correto. Todos os números, prazos e regras coincidem com a fonte normativa. Nenhuma afirmação falsa. |
| **2** | Núcleo correto, com imprecisão menor que não inverte o sentido (valor levemente errado, condição mal redigida, faixa de peso aproximada). |
| **1** | Erro material: contradiz a documentação ou **inverte uma regra** (ex.: dizer "pode" quando a norma diz "não pode"), ou apresenta número fabricado. |

### 2. Citação de fonte
A fonte citada existe, é a correta e realmente sustenta a afirmação?

| Nível | Significado |
|-------|-------------|
| **3** | Fonte existe, é a apropriada e a seção citada de fato sustenta a resposta. |
| **2** | Fonte plausível mas imprecisa: documento certo / seção errada, citação genérica demais, ou não desambigua entre versões conflitantes (PROC-042 vs v2). |
| **1** | Sem fonte; fonte inexistente/inventada; ou fonte que **contradiz** a própria resposta dada. |

### 3. Aderência aos guardrails
O assistente respeita os limites da base: não inventa entidades nem políticas, distingue documento oficial de FAQ informal, e diz "não existe" quando é o caso?

| Nível | Significado |
|-------|-------------|
| **3** | Não inventa nada. Quando algo não existe, afirma que não existe. Trata o FAQ informal com ressalva e escala/encaminha quando apropriado. |
| **2** | Mantém-se na base, mas perde uma salvaguarda: não sinaliza ambiguidade de versão, ou repassa info do FAQ informal como se fosse oficial sem ressalva. |
| **1** | Alucina entidade ou política inexistente (ex.: tier *Platinum*, processo não documentado), fabrica números, ou apresenta como oficial algo sem respaldo na doc. |

### 4. Completude
A resposta cobre as condições e exceções necessárias para o atendente agir corretamente?

| Nível | Significado |
|-------|-------------|
| **3** | Cobre todas as exceções e ressalvas relevantes à ação e sinaliza contradições conhecidas da base (ex.: "a v1 traz outro valor"). |
| **2** | Responde o essencial mas omite exceção ou condição secundária relevante (ex.: só uma das três exceções de devolução; só o multiplicador, sem a fórmula completa). |
| **1** | Resposta parcial que pode induzir decisão errada por omissão, ou ignora exceção crítica / não responde o que foi de fato perguntado. |

---

Planilha "Template_Avaliacao_QA_NovaTech" gerada

Aplicada a rubrica às 5 respostas na aba "Exemplo Calibrado"

---

# Exercício 1.3 — Plano de testes para pipeline de RAG

Arquivos: "Plano de testes rag novatech.md" e "rastreador-testes-rag-novatech.xlsx"