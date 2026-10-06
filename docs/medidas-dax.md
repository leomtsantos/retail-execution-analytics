# Medidas DAX — seleção

Este documento destaca algumas das regras analíticas usadas no dashboard. A definição completa das medidas também pode ser consultada no modelo semântico PBIP.

## Métricas base

```DAX
Total Planejado = SUM(FatoPlanejamento[MetaPlanejada])

Total Avaliado = SUM(FatoExecucao[Meta])

Total Executado = SUM(FatoExecucao[Executado])

Total Gap = SUM(FatoExecucao[Gap])

Taxa de Execução =
DIVIDE([Total Executado], [Total Avaliado], 0)

Taxa de Gap =
DIVIDE([Total Gap], [Total Avaliado], 0)
```

## Comparação com o mês anterior

```DAX
Taxa de Execução Mês Anterior =
CALCULATE(
    [Taxa de Execução],
    DATEADD(DimCalendario[Data], -1, MONTH)
)

Variação Execução p.p. =
([Taxa de Execução] - [Taxa de Execução Mês Anterior]) * 100
```

## Principal causa de gap

```DAX
Principal Causa Gap =
VAR TabelaCausas =
    ADDCOLUMNS(
        ALLSELECTED(DimMotivoGap[MotivoMacro]),
        "@Gap", CALCULATE([Total Gap])
    )
VAR Principal =
    TOPN(
        1,
        TabelaCausas,
        [@Gap], DESC,
        DimMotivoGap[MotivoMacro], ASC
    )
RETURN
    MAXX(Principal, DimMotivoGap[MotivoMacro])
```

## Tarefa crítica

```DAX
Tarefa Crítica =
VAR TabelaTarefas =
    ADDCOLUMNS(
        ALLSELECTED(DimTarefa[Tarefa]),
        "@Taxa", CALCULATE([Taxa de Gap])
    )
VAR Principal =
    TOPN(
        1,
        TabelaTarefas,
        [@Taxa], DESC,
        DimTarefa[Tarefa], ASC
    )
RETURN
    MAXX(Principal, DimTarefa[Tarefa])
```

## Formatação condicional por canal

A categoria com maior taxa de gap no contexto selecionado recebe vermelho; as demais permanecem neutras.

```DAX
Cor Gap Canal =
VAR RankingCanal =
    RANKX(
        ALLSELECTED(DimLoja[Canal]),
        [Taxa de Gap],
        ,
        DESC,
        DENSE
    )
RETURN
    IF(
        ISBLANK([Taxa de Gap]),
        "#94A3B8",
        IF(RankingCanal = 1, "#DC2626", "#94A3B8")
    )
```

## Formatação condicional por ambiente

```DAX
Cor Gap Ambiente =
VAR RankingAmbiente =
    RANKX(
        ALLSELECTED(DimLoja[AmbienteVarejo]),
        [Taxa de Gap],
        ,
        DESC,
        DENSE
    )
RETURN
    IF(
        ISBLANK([Taxa de Gap]),
        "#94A3B8",
        IF(RankingAmbiente = 1, "#DC2626", "#94A3B8")
    )
```
