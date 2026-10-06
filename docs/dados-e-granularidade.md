# Dados e granularidade

Todos os dados deste projeto são sintéticos e foram criados exclusivamente para uso público em portfólio.

## Tabelas

- **DimCalendario** — calendário de 2026 usado para filtros e inteligência de tempo.
- **DimLoja** — atributos das lojas, incluindo regional, canal, bandeira e ambiente de varejo.
- **DimTarefa** — catálogo das tarefas de execução avaliadas em loja.
- **DimEquipe** — estrutura sintética da equipe de campo.
- **DimMotivoGap** — causas macro e detalhadas para falhas de execução.
- **FatoExecucao** — registros de avaliação e execução das tarefas.
- **FatoPlanejamento** — metas planejadas por loja, tarefa e período.

## Regra analítica central

O dashboard organiza a análise na sequência:

**Planejado → Avaliado → Executado → Gap → Causa → Local/Equipe/Tarefa**

A taxa de execução é calculada sobre o total avaliado, enquanto a taxa de gap representa a proporção de registros avaliados com falha de execução.

Para a descrição campo a campo, consulte `DicionarioDados.csv` na raiz do repositório.
