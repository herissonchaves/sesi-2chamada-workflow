# Workflow: Gerador de Provas de 2ª Chamada — SESI

Workflow Antigravity para geração automática de **provas de 2ª chamada** com versão regular
e versão adaptada AEE, a partir de atividades depositadas pelo professor.

---

## Como usar

### 1. Deposite as atividades na pasta `entrada/`

Coloque na pasta `entrada/` qualquer arquivo com as atividades, exercícios ou provas que
servirão de referência temática:

- Arquivos de texto (`.txt`, `.md`)
- PDFs de atividades ou provas anteriores
- Imagens de folhas de questões
- Documentos Word (`.docx`)

> O agente **não copia** as questões — usa os arquivos apenas para identificar os objetos de
> conhecimento e o nível de exigência para criar as questões inéditas.

### 2. Acione o agente no Antigravity

Execute o agente normalmente no Google Antigravity. O fluxo automático é:

```
entrada/ → [gerador-prova-2chamada] → prova regular → [adaptacao-aee-prova] → prova AEE
```

### 3. Colete os resultados em `saida/`

Para cada conjunto de arquivos processados, serão gerados dois arquivos em `saida/`:

| Arquivo | Descrição |
|---|---|
| `prova_2chamada_[TOPICO]_regular.md` | Prova completa com 5 objetivas (A–E) + 5 discursivas |
| `prova_2chamada_[TOPICO]_AEE.md` | Versão adaptada com 3 alternativas + discursivas acessíveis |

Ambos os arquivos incluem:
- Gabarito completo
- Critérios de correção (discursivas)
- Bloco de Alinhamento Pedagógico SESI (competências, habilidades, descritores, Bloom)

---

## Estrutura do projeto

```
sesi-2chamada-workflow/
│
├── AGENT.md                                    ← comportamento global do agente
├── README.md                                   ← este arquivo
│
├── entrada/                                    ← deposite aqui as atividades de referência
├── saida/                                      ← provas geradas aparecerão aqui
│
└── .agents/
    └── skills/
        ├── gerador-prova-2chamada/
        │   └── SKILL.md                        ← gera a prova regular de 10 questões
        └── adaptacao-aee-prova/
            └── SKILL.md                        ← gera a versão AEE/NEE adaptada
```

---

## O que cada prova contém

### Prova Regular (`_regular.md`)

| Seção | Detalhe |
|---|---|
| Parte I — Objetivas | 5 questões com alternativas A a E |
| Parte II — Discursivas | 5 questões com espaço para resposta |
| Gabarito (uso do professor) | Tabela com respostas das objetivas |
| Gabaritos discursivos | Resposta-modelo + critérios de correção |
| Bloco de Alinhamento SESI | Competência, habilidade, descritor, Bloom, justificativa |

### Prova Adaptada AEE (`_AEE.md`)

| Seção | Detalhe |
|---|---|
| Identificação "VERSÃO ADAPTADA" | Presente no cabeçalho |
| Parte I — Múltipla escolha | 5 questões com alternativas a, b, c (3 opções) |
| Parte II — Dissertativas | 5 questões com comando único e simplificado |
| Critérios de correção adaptados | Reconhece respostas parciais e raciocínio demonstrado |
| Bloco de Alinhamento SESI | Mesmo da versão regular + nota de adaptação AEE |

---

## Convenções de nomenclatura

O `[TOPICO]` no nome do arquivo é gerado automaticamente a partir do objeto de conhecimento
principal identificado. Exemplos:

- `prova_2chamada_cinematica_regular.md`
- `prova_2chamada_termodinamica_AEE.md`
- `prova_2chamada_eletrodinamica_regular.md`
- `prova_2chamada_genetica_AEE.md`

---

## Créditos

Desenvolvido para o uso do **Prof. Hérisson Chaves**
Componente: Ciências da Natureza e suas Tecnologias
Instituição: SESI São Luís — Rede SESI de Educação do Maranhão
