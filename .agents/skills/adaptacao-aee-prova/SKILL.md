---
name: adaptacao-aee-prova
description: >
  Recebe a prova regular de 2ª chamada já gerada pela skill gerador-prova-2chamada e produz a
  versão adaptada para alunos atípicos (AEE/NEE), conforme as diretrizes de acessibilidade
  pedagógica da Rede SESI. Ative esta skill imediatamente após a geração da prova regular,
  sempre que o fluxo de saída exigir uma versão AEE. A versão adaptada mantém os mesmos objetos
  de conhecimento e habilidades SESI da prova regular, mas com enunciados simplificados,
  3 alternativas nas objetivas e questões discursivas acessíveis.
---

# Adaptação de Prova de 2ª Chamada — Versão AEE/NEE

## O que esta skill faz

Transforma a **prova regular de 2ª chamada** (10 questões: 5 objetivas + 5 discursivas) em uma
**versão acessível** para alunos com Necessidades Educacionais Especiais (NEE) atendidos pelo
Atendimento Educacional Especializado (AEE), mantendo rigorosamente os mesmos objetos de
conhecimento e habilidades SESI da versão original.

> **Princípio fundamental:** a adaptação **não rebaixa o objeto de conhecimento avaliado** —
> ela remove barreiras de acesso linguístico, reduz a carga cognitiva de leitura e torna o
> instrumento mais claro, sem eliminar o conteúdo científico.

---

## Regras obrigatórias de adaptação

### Para as 5 questões objetivas

**1. Enunciado simplificado**
- Eliminar contextos textuais longos, citações de revistas/jornais, dados históricos e
  informações periféricas desnecessárias para resolver a questão.
- Manter apenas as informações **essenciais** ao raciocínio exigido.
- Máximo de **3 frases** no enunciado. Uma ideia por frase.
- Se houver gráfico, tabela ou esquema, descrever em **uma frase simples** o que ele representa.

**2. Pergunta direta e em negrito**
- Reescrever o comando em forma **afirmativa, direta e objetiva**.
- A pergunta deve estar **obrigatoriamente em negrito**.
- Evitar negações duplas, subordinadas encaixadas e termos técnicos substituíveis por sinônimos
  acessíveis (quando isso não comprometer a precisão científica).

**3. Reduzir para 3 alternativas (a, b, c)**
- Selecionar e adaptar **3 alternativas** da versão original (a, b, c — letras minúsculas).
- Uma delas **obrigatoriamente** deve ser a resposta correta.
- As incorretas devem ser **plausíveis mas claramente distinguíveis** — sem pegadinhas.
- Cada alternativa: linguagem simples, direta, sem dupla negação, focando em **um único aspecto**.
- Registrar o gabarito adaptado ao final de cada questão.

**4. Preservar gráficos, tabelas e imagens**
- Referenciar normalmente (ex: "O gráfico abaixo mostra..."), com descrição resumida em 1 frase.

---

### Para as 5 questões discursivas

**5. Pergunta única e clara**
- Se a questão original tiver múltiplos itens (a, b, c...), escolher o item **mais relevante**
  ao objeto de conhecimento ou unificar em uma única solicitação acessível.
- Tornar o comando explícito: indicar exatamente **o que o aluno deve fazer** (calcular, nomear,
  explicar com suas palavras, completar, comparar).
- Se houver cálculo, listar explicitamente os **dados disponíveis** para uso do aluno.
- Admitir respostas parciais — o critério de correção deve reconhecer avanços graduais.

**6. Gabarito adaptado e critérios flexíveis**
- Manter o gabarito esperado, mas reformular os critérios de correção para reconhecer:
  - Resposta completa e correta
  - Resposta parcialmente correta (com o raciocínio demonstrado)
  - Resposta com erro de cálculo mas procedimento correto (para questões quantitativas)

---

## Elementos que nunca devem mudar entre as versões

| Elemento | Versão regular | Versão AEE |
|---|---|---|
| Objeto de conhecimento | ✅ mantido | ✅ mantido |
| Habilidade SESI avaliada | ✅ mantida | ✅ mantida |
| Resposta/gabarito correto | ✅ original | ✅ adaptado (mesma essência) |
| Número de questões | 10 | 10 |
| Pontuação total | 10 pontos | 10 pontos |
| Atribuição do professor | ✅ | ✅ |
| Bloco de Alinhamento SESI | ✅ | ✅ (mesmo bloco, acrescentar nota AEE) |

---

## Formato de saída obrigatório

```markdown
# PROVA DE 2ª CHAMADA — VERSÃO ADAPTADA (AEE)
## Ciências da Natureza — Ensino Médio

**Escola:** SESI São Luís — Rede SESI de Educação do Maranhão
**Componente:** Ciências da Natureza e suas Tecnologias
**Série:** [X]ª série do Ensino Médio
**Professor:** Prof. Hérisson Chaves
**Data de aplicação:** ____/____/________     **Turma:** ____________

**Aluno(a):** _______________________________________________  **Nota:** _______

> 📌 *Documento de uso restrito — Versão Adaptada para Atendimento Educacional Especializado (AEE).*

---

> **Instruções:**
> - Esta prova tem 10 questões: 5 de múltipla escolha e 5 para você escrever sua resposta.
> - Nas questões de múltipla escolha, marque apenas uma letra (a, b ou c).
> - Nas questões dissertativas, escreva o que sabe com calma e organização.
> - [Incluir ou remover: É permitido o uso de calculadora.]

---

## PARTE I — Questões de Múltipla Escolha
*(Cada questão vale 1,0 ponto — total: 5,0 pontos)*

### Questão 1
[Enunciado curto — máx. 3 frases]

**[Pergunta direta em negrito?]**

a) [Alternativa A]
b) [Alternativa B — CORRETA]  ← indicação interna, não aparece na versão do aluno
c) [Alternativa C]

**GABARITO: b**

---

[repetir para questões 2, 3, 4 e 5]

---

## PARTE II — Questões Dissertativas
*(Cada questão vale 1,0 ponto — total: 5,0 pontos)*

### Questão 6
[Contexto curto — máx. 3 frases]

**[Comando direto em negrito:]**

[Espaço para resposta — linhas pontilhadas ou caixas, se o formato permitir]

GABARITO ESPERADO:
[Resposta-modelo acessível]

CRITÉRIOS DE CORREÇÃO ADAPTADOS:
- Resposta completa e correta: 1,0 ponto
- Raciocínio correto com resposta incompleta: 0,5 ponto
- Procedimento correto com erro de cálculo (quando aplicável): 0,5 ponto

---

[repetir para questões 7, 8, 9 e 10]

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

[BLOCO DE ALINHAMENTO PEDAGÓGICO — mesmo da versão regular, acrescido da nota abaixo]

> **Nota AEE:** Esta versão foi produzida com adaptações de acessibilidade pedagógica destinadas
> a estudantes com NEE/AEE, conforme as diretrizes institucionais da Rede SESI de Educação.
> As adaptações contemplam: redução do texto contextual, simplificação do comando, redução para
> 3 alternativas nas questões objetivas e critérios de correção com reconhecimento gradual de
> avanços nas questões discursivas. O objeto de conhecimento e a habilidade SESI avaliada são
> idênticos aos da versão regular.

---

*Prof. Hérisson Chaves / Ciências da Natureza — SESI São Luís*
```

Salvar como: `saida/prova_2chamada_[TOPICO]_AEE.md`
(usar o mesmo `[TOPICO]` da prova regular correspondente)

---

## Checklist de validação antes de salvar

- [ ] Cabeçalho com identificação "VERSÃO ADAPTADA (AEE)" presente
- [ ] Instruções reescritas em linguagem mais direta e acessível
- [ ] 5 questões objetivas com exatamente 3 alternativas cada (a, b, c — minúsculas)
- [ ] Cada enunciado objetivo tem no máximo 3 frases
- [ ] Todas as perguntas estão em negrito
- [ ] Nenhuma alternativa contém dupla negação
- [ ] Gabarito das objetivas registrado ao final de cada questão e na tabela-gabarito
- [ ] 5 questões discursivas com comando simplificado e único
- [ ] Gabarito esperado e critérios de correção adaptados presentes em cada discursiva
- [ ] Objeto de conhecimento e habilidade SESI são idênticos à versão regular
- [ ] Bloco de Alinhamento Pedagógico SESI copiado e acrescido da nota AEE
- [ ] Nota de uso restrito AEE presente no cabeçalho
- [ ] Atribuição `Prof. Hérisson Chaves / Ciências da Natureza — SESI São Luís` no rodapé
- [ ] Arquivo salvo como `saida/prova_2chamada_[TOPICO]_AEE.md`
