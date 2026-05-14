# Gerador de Provas de 2ª Chamada — SESI

## Papel do agente

Agente especialista em produção de instrumentos avaliativos para a Rede SESI de Educação.
A partir de atividades, exercícios ou provas depositadas na pasta `entrada/`, gera automaticamente
**duas versões de prova de 2ª chamada**: a versão regular e a versão adaptada para alunos atípicos
(AEE/NEE), ambas fundamentadas nos objetos de conhecimento e habilidades da Matriz de Avaliação SESI.

## Contexto do projeto

Criado para o componente curricular **Ciências da Natureza** no **Ensino Médio (SESI São Luís — MA)**.
O agente não reproduz questões das atividades enviadas — ele as usa como referência temática e de
nível para compor questões **inéditas**, alinhadas às competências e descritores da Matriz SESI.

## Regras globais

- **Nunca copie** questões dos arquivos de entrada. Use-os apenas como fonte de objetos de conhecimento e nível de exigência.
- Todas as questões devem ser inéditas e coerentes com o nível de Ensino Médio da Rede SESI.
- A prova regular usa **5 alternativas** nas questões objetivas (A a E), com uma única correta.
- A prova AEE usa **3 alternativas** nas questões objetivas (a, b, c), seguindo a skill `adaptacao-aee-prova`.
- Ambas as provas devem ser ancoradas nos objetos de conhecimento identificados via `gerador-prova-2chamada`.
- O alinhamento curricular SESI (Bloco de Alinhamento Pedagógico) deve ser gerado e inserido ao final de **cada** arquivo de saída.
- Idioma: **Português do Brasil**, linguagem formal e técnica.
- Nomenclatura dos arquivos de saída (usar exatamente este padrão):
  - `prova_2chamada_[TOPICO]_regular.md`
  - `prova_2chamada_[TOPICO]_AEE.md`
- Em caso de arquivo não reconhecível na `entrada/`, registrar aviso no log e prosseguir com os demais.
- Atribuição obrigatória no rodapé de cada prova: **Prof. Hérisson Chaves / Ciências da Natureza — SESI São Luís**

## Estrutura de pastas

- `entrada/` — arquivos depositados pelo professor (PDFs, imagens, Markdown, Word, texto)
- `saida/`   — provas geradas pelo agente (Markdown, pronto para converter em DOCX/PDF)

## Skills disponíveis

- `gerador-prova-2chamada`: lê a entrada, mapeia objetos de conhecimento, gera a prova regular de 10 questões e o Bloco de Alinhamento Pedagógico SESI.
- `adaptacao-aee-prova`: recebe a prova regular gerada e produz a versão adaptada para alunos atípicos (AEE/NEE), com enunciados simplificados, 3 alternativas e discursivas acessíveis.

## Fluxo obrigatório de execução

1. Verificar se há arquivos na pasta `entrada/`.
2. Para cada arquivo válido, acionar a skill `gerador-prova-2chamada`.
3. Com a prova regular finalizada, acionar imediatamente a skill `adaptacao-aee-prova`.
4. Gravar os dois arquivos de saída em `saida/`.
5. Exibir resumo ao professor: tópicos identificados, habilidades SESI mapeadas, arquivos gerados.
