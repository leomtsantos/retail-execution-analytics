# Retail Execution Analytics

Projeto de Business Intelligence desenvolvido em Power BI para analisar a execução de materiais promocionais e pontos extras no varejo, comparando o que foi planejado com o que realmente foi executado em campo.

O projeto foi construído com dados 100% sintéticos e reúne preparação dos dados, modelagem dimensional, regras de negócio, medidas em DAX e duas visões analíticas no Power BI.

## Sobre o projeto

A ideia deste projeto surgiu a partir da minha experiência profissional trabalhando com BI e dados em uma operação de Trade Marketing da NIVEA/Beiersdorf.

Nesse contexto, trabalhei com tratamento e análise de dados de execução no varejo, construção e manutenção de indicadores, automações e dashboards utilizados no acompanhamento da operação.

Essa experiência me deu bastante contato com desafios reais envolvendo qualidade de dados, regras de negócio, acompanhamento de execução e transformação de dados em informações úteis para a operação.

Como os dados, arquivos e dashboards utilizados profissionalmente são confidenciais, decidi transformar esse conhecimento em um projeto de portfólio utilizando apenas dados sintéticos.

O objetivo não foi reproduzir um dashboard utilizado pela empresa, mas partir de um problema de negócio que eu já conhecia para desenvolver uma solução nova, com outra base de dados, nova modelagem e uma abordagem visual própria.

## Cenário de negócio

O projeto simula uma operação de Trade Marketing de uma empresa de bens de consumo.

Nesse cenário, materiais promocionais e pontos extras são planejados para diferentes lojas do varejo. Depois, uma equipe de campo realiza as visitas e registra se aquilo que foi planejado foi realmente executado.

A partir desses registros, a análise segue uma lógica simples:

**Planejado → Executado → Gap → Causa → Localização do problema**

Quando uma execução não acontece como esperado, o objetivo não é apenas contabilizar o gap, mas entender:

- onde ele aconteceu;
- qual tarefa estava envolvida;
- qual foi a causa;
- em quais canais e ambientes de varejo os problemas estão concentrados;
- quais regiões e tarefas merecem maior atenção.

## Dashboard

O relatório foi dividido em duas páginas.

### 1. Visão Executiva

A primeira página apresenta uma visão geral da operação e foi construída para responder rapidamente perguntas como:

- quanto foi planejado;
- quanto foi executado;
- qual é a taxa de execução;
- quantos gaps foram identificados;
- como a execução evolui ao longo do tempo;
- quais regionais apresentam maior criticidade;
- quais são as principais causas dos gaps.

![Visão Executiva](docs/visao-executiva.png)

### 2. Análise de Gaps

A segunda página aprofunda a investigação dos problemas encontrados na execução.

O objetivo é sair da visão geral e entender **por que os gaps estão acontecendo e onde eles estão concentrados**.

A análise considera:

- causas macro;
- causas detalhadas;
- canal;
- ambiente de varejo;
- tarefa;
- concentração de gaps por tarefa e causa;
- taxa de gap por tarefa.

![Análise de Gaps](docs/analise-gaps.png)

## Modelo de dados

O modelo foi estruturado seguindo uma abordagem dimensional, separando dimensões e fatos.

### Dimensões

- `DimCalendario`
- `DimLoja`
- `DimEquipe`
- `DimTarefa`
- `DimMotivoGap`

### Fatos

- `FatoPlanejamento`
- `FatoExecucao`

A `FatoPlanejamento` representa aquilo que deveria ser executado.

A `FatoExecucao` contém os registros da execução em campo e permite comparar o resultado realizado com as metas e identificar os gaps.

De forma simplificada:

```text
DimCalendario ─────┐
DimLoja ───────────┤
DimTarefa ─────────┼── FatoExecucao
DimEquipe ─────────┤
DimMotivoGap ──────┘

DimCalendario ─────┐
DimLoja ───────────┼── FatoPlanejamento
DimTarefa ─────────┘
```

Essa estrutura permite analisar os indicadores por diferentes dimensões sem concentrar todas as informações em uma única tabela.

## Principais indicadores

Entre as medidas utilizadas no dashboard estão:

- Total Planejado
- Total Avaliado
- Total Executado
- Total Gap
- Taxa de Execução
- Taxa de Gap
- Lojas com Gap
- Lojas Avaliadas
- % de Lojas com Gap
- Taxa de Execução do Mês Anterior
- Variação da Execução em pontos percentuais
- Principal Causa de Gap
- Regional Crítica
- Tarefa Crítica

Também foram criadas medidas auxiliares para formatação condicional e comportamento dinâmico dos visuais.

Um exemplo é a Taxa de Execução:

```DAX
Taxa de Execução =
DIVIDE(
    [Total Executado],
    [Total Avaliado],
    0
)
```

E a Taxa de Gap:

```DAX
Taxa de Gap =
DIVIDE(
    [Total Gap],
    [Total Avaliado],
    0
)
```

Além dos cálculos básicos, o projeto utiliza contexto de filtro, `CALCULATE`, `ALLSELECTED`, `RANKX`, `TOPN`, `DATEADD` e outras funções para construir análises dinâmicas.

## Regras visuais

Procurei utilizar cores com significado analítico, e não apenas como elemento estético.

Por exemplo:

- vermelho representa maior criticidade;
- âmbar representa situações de atenção;
- cinza representa categorias sem destaque crítico;
- verde é utilizado para resultados positivos.

As regras são dinâmicas. Isso significa que a categoria destacada pode mudar de acordo com os filtros aplicados no relatório.

No ranking de tarefas, por exemplo, a tarefa com maior taxa de gap é destacada automaticamente.

## Dados

Todos os dados disponibilizados neste repositório são **100% sintéticos** e foram criados exclusivamente para este projeto de portfólio.

A base simula uma operação com aproximadamente:

- 100 lojas;
- 30 promotores;
- 10 supervisores;
- 8 tipos de tarefa;
- 12 meses de operação;
- mais de 9 mil registros de execução.

Foram inseridos padrões nos dados para permitir análises e identificação de comportamentos diferentes entre regiões, canais, tarefas e causas de gap.

**Nenhum dado, arquivo, dashboard ou material confidencial da NIVEA/Beiersdorf foi utilizado ou publicado neste projeto.**

Minha experiência profissional serviu apenas como referência de domínio para a definição do problema de negócio, das regras e dos indicadores analisados.

## Tecnologias utilizadas

- Power BI
- Power Query
- DAX
- Modelagem dimensional
- CSV
- Power BI Project (PBIP/PBIR)
- Git / GitHub

## Estrutura do repositório

```text
retail-execution-analytics/
│
├── README.md
├── data/
│   ├── DimCalendario.csv
│   ├── DimEquipe.csv
│   ├── DimLoja.csv
│   ├── DimMotivoGap.csv
│   ├── DimTarefa.csv
│   ├── FatoExecucao.csv
│   └── FatoPlanejamento.csv
│
├── dashboard/
│   └── Retail Execution Analytics.pbix
│
├── docs/
│   ├── visao-executiva.png
│   ├── analise-gaps.png
│   └── modelo-dados.png
│
└── pbip/
    └── projeto Power BI
```

## Como executar

Para visualizar o dashboard diretamente, basta abrir o arquivo:

```text
dashboard/Retail Execution Analytics.pbix
```

utilizando o Power BI Desktop.

O repositório também contém a versão do projeto em formato PBIP, permitindo visualizar a estrutura do relatório e do modelo semântico de forma versionável.

Caso seja necessário atualizar os dados a partir dos CSVs, os caminhos das fontes no Power Query podem precisar ser ajustados para o diretório local onde o repositório foi clonado.

## O que busquei demonstrar

Mais do que construir um dashboard visualmente agradável, quis utilizar este projeto para demonstrar o processo completo de transformar dados em uma análise de negócio.

O desenvolvimento passou por:

**dados sintéticos → tratamento → modelagem → regras de negócio → DAX → visualização → análise**

Esse projeto também representa uma conexão entre minha experiência anterior trabalhando com BI e dados e o caminho que venho construindo em direção à Engenharia de Dados.

Nos meus outros projetos de portfólio, venho trabalhando mais diretamente com pipelines, bancos de dados, transformação de dados, orquestração e cloud. Aqui, o objetivo foi mostrar a outra ponta desse processo: como dados bem estruturados chegam até uma camada analítica capaz de apoiar decisões de negócio.

## Autor

**Leonardo Santos**

Profissional com experiência em BI e dados, atualmente aprofundando conhecimentos e desenvolvendo projetos voltados para Engenharia de Dados.