---
name: gerador-prova-2chamada
description: >
  Gera a prova regular de 2ª chamada da Rede SESI de Educação com 10 questões (5 objetivas com
  5 alternativas + 5 discursivas), a partir de atividades, exercícios ou provas depositadas na
  pasta entrada/. Ative esta skill sempre que houver arquivos na pasta entrada/ e o objetivo for
  produzir um instrumento avaliativo de 2ª chamada para o Ensino Médio — Ciências da Natureza SESI.
  A skill também gera o Bloco de Alinhamento Pedagógico SESI ao final do documento.
---

# Gerador de Prova de 2ª Chamada — Versão Regular

## O que esta skill faz

Lê os arquivos depositados na pasta `entrada/`, identifica os **objetos de conhecimento** e o
**nível de exigência cognitiva** do material recebido, mapeia as habilidades da **Matriz de
Avaliação SESI** correspondentes e compõe uma prova de 2ª chamada inédita com:

- **5 questões objetivas** — cada uma com 5 alternativas (A a E), uma única correta
- **5 questões discursivas** — com gabarito esperado e critérios de correção

---

## Fluxo de execução obrigatório

### Etapa 1 — Leitura e extração temática

1. Abrir cada arquivo presente em `entrada/` (PDF, imagem, Markdown, DOCX, texto).
2. Identificar e listar:
   - **Objetos de conhecimento** abordados (ex: Cinemática, Termodinâmica, Óptica Geométrica, Eletrodinâmica, Genética, Reações Químicas etc.)
   - **Tipo de conteúdo** predominante: conceitual, procedimental, quantitativo (cálculo), interpretativo (gráficos/tabelas), contextualizado (situação-problema)
   - **Série do EM** indicada ou inferida (1ª, 2ª ou 3ª série)
   - **Nível de exigência** predominante: reconhecimento, compreensão, aplicação ou análise

3. Consolidar a lista de tópicos encontrados — será usada como escopo da prova.

> ⚠️ **Regra inegociável:** nunca reaproveite enunciados, dados ou contextos dos arquivos de
> entrada. Use-os exclusivamente para mapear o conteúdo. Todas as questões devem ser **inéditas**.

---

### Etapa 2 — Mapeamento curricular SESI

Para cada objeto de conhecimento identificado, mapear a habilidade correspondente da
**Matriz de Avaliação SESI — Ciências da Natureza — Ensino Médio**, seguindo o formato:

```
SESI.EM13CNT[código].[letra].[número]
```

Identificar:
- Competência (C1, C2 ou C3)
- Habilidade(s) prioritária(s)
- Descritor(es)-alvo (1 a 4)
- Processo cognitivo de Bloom correspondente

Se houver múltiplos tópicos, selecione **até 3 habilidades-eixo** para ancorar a prova.

---

### Etapa 3 — Composição das questões objetivas (5 questões)

Para cada questão objetiva, siga estas diretrizes obrigatórias:

**Estrutura obrigatória de cada questão:**

```
[N]. [Contexto situacional ou informação introdutória — 2 a 5 linhas]

[Comando/Pergunta clara e direta]

A) [Alternativa incorreta plausível]
B) [Alternativa incorreta plausível]
C) [Alternativa incorreta plausível]
D) [Alternativa incorreta plausível]
E) [Alternativa CORRETA]  ← gabarito indicado internamente

GABARITO: E
```

**Regras para as questões objetivas:**

- Distribuir as questões entre os objetos de conhecimento identificados (não concentrar tudo em um único tópico)
- Cada questão deve mobilizar um único objeto de conhecimento principal
- Alternar os tipos: pelo menos 2 questões com cálculo, 2 contextualizadas (situação real/tecnológica), 1 interpretativa (gráfico, tabela ou esquema descrito)
- As alternativas incorretas devem representar **erros conceituais plausíveis** ou **erros de raciocínio típicos** — sem pegadinhas artificiais
- A posição da alternativa correta deve variar entre as 5 questões (não repetir sempre E)
- Nível de exigência mínimo: **compreensão e aplicação** (Bloom)
- Linguagem formal, rigorosa, sem coloquialismos

---

### Etapa 4 — Composição das questões discursivas (5 questões)

Para cada questão discursiva, siga estas diretrizes obrigatórias:

**Estrutura obrigatória de cada questão:**

```
[N]. [Contexto situacional — 2 a 4 linhas]

[Comando discursivo com verbo operatório explícito: explique, calcule, justifique, analise,
compare, determine, descreva...]

GABARITO ESPERADO:
[Resposta-modelo completa com os elementos que o aluno deve mencionar/calcular]

CRITÉRIOS DE CORREÇÃO:
- [Elemento 1 obrigatório — X pontos]
- [Elemento 2 obrigatório — X pontos]
- [Elemento complementar opcional — X pontos]
```

**Regras para as questões discursivas:**

- Distribuir entre diferentes objetos de conhecimento da prova
- Incluir ao menos 2 questões com cálculo ou demonstração quantitativa
- Incluir ao menos 1 questão de análise ou explicação de fenômeno
- Incluir ao menos 1 questão que articule Ciências da Natureza com contexto social, tecnológico ou ambiental (CTSA)
- Critérios de correção devem ser objetivos e somarem 10 pontos por questão
- Verbos operatórios precisos: *calcule, explique, justifique, compare, analise, determine, descreva, interprete*

---

### Etapa 5 — Montagem do documento de saída

Estruturar o arquivo Markdown de saída com este template:

```markdown
# PROVA DE 2ª CHAMADA
## Ciências da Natureza — Ensino Médio

**Escola:** SESI São Luís — Rede SESI de Educação do Maranhão
**Componente:** Ciências da Natureza e suas Tecnologias
**Série:** [X]ª série do Ensino Médio
**Professor:** Prof. Hérisson Chaves
**Data de aplicação:** ____/____/________     **Turma:** ____________

**Aluno(a):** _______________________________________________  **Nota:** _______

---

> **Instruções:**
> - Esta prova contém 10 questões: 5 objetivas e 5 discursivas.
> - Nas questões objetivas, marque apenas uma alternativa.
> - Nas questões discursivas, desenvolva sua resposta com clareza e organização.
> - É permitido o uso de calculadora [incluir ou remover conforme orientação do professor].

---

## PARTE I — Questões Objetivas
*(Cada questão vale 1,0 ponto — total: 5,0 pontos)*

[QUESTÕES 1 A 5]

---

## PARTE II — Questões Discursivas
*(Cada questão vale 1,0 ponto — total: 5,0 pontos)*

[QUESTÕES 6 A 10]

---

## GABARITO — PARTE I (USO EXCLUSIVO DO PROFESSOR)

| Questão | Gabarito |
|---------|---------|
| 1 | [letra] |
| 2 | [letra] |
| 3 | [letra] |
| 4 | [letra] |
| 5 | [letra] |

---

[BLOCO DE ALINHAMENTO PEDAGÓGICO — inserido pela skill sesi-matriz]

---

*Prof. Hérisson Chaves / Ciências da Natureza — SESI São Luís*
```

Salvar como: `saida/prova_2chamada_[TOPICO]_regular.md`
(onde `[TOPICO]` é o objeto de conhecimento principal, em minúsculas com underscores, ex: `termodinamica`, `cinematica`, `eletrodinamica`)

---

### Etapa 6 — Bloco de Alinhamento Pedagógico SESI

Ao final do documento, inserir o Bloco de Alinhamento Pedagógico completo conforme o
template da skill `sesi-matriz`, preenchendo:

- Nível de ensino e série identificados
- Competência(s) mobilizada(s) (C1, C2 ou C3)
- Habilidade(s) priorizada(s) com código no formato `SESI.EM13CNT[código].[letra].[número]`
- Descritor(es)-alvo com texto integral
- Processo cognitivo de Bloom
- Justificativa pedagógica da prova como instrumento avaliativo
- Observações curriculares relevantes

---

## Checklist de validação antes de salvar

- [ ] Nenhuma questão foi copiada dos arquivos de entrada
- [ ] 5 questões objetivas com 5 alternativas cada (A a E)
- [ ] Gabarito das objetivas registrado ao final do documento
- [ ] 5 questões discursivas com gabarito esperado e critérios de correção
- [ ] Distribuição equilibrada entre os objetos de conhecimento identificados
- [ ] Pelo menos 2 questões quantitativas (cálculo) no total
- [ ] Pelo menos 1 questão CTSA (contextualização sociocientífica)
- [ ] Cabeçalho da prova preenchido com os dados institucionais
- [ ] Atribuição `Prof. Hérisson Chaves / Ciências da Natureza — SESI São Luís` no rodapé
- [ ] Bloco de Alinhamento Pedagógico SESI inserido ao final
- [ ] Arquivo salvo como `saida/prova_2chamada_[TOPICO]_regular.md`
