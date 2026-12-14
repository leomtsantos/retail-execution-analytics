**English** | [Português (BR)](README.pt-BR.md)

# Retail Execution Analytics

A Power BI project analyzing promotional materials and secondary displays in retail stores, comparing planned activities with actual field execution. It combines synthetic data, data preparation, dimensional modeling, business rules, DAX measures and two analytical report pages.

## Background

The project draws on my professional BI experience in the NIVEA/Beiersdorf trade marketing operation, where I worked with retail execution data, operational indicators, automation and dashboards. It addresses a familiar business problem through a new dataset, model and visual approach rather than reproducing a company dashboard. No confidential company data, files or materials were used.

## Business scenario

The simulated consumer goods operation plans promotional activities across retail stores. Field teams visit stores and record actual execution.

**Planned → Executed → Gap → Cause → Location**

The analysis identifies where gaps occur, which tasks and causes are involved, and which regions, channels and retail environments require attention.

## Dashboard

### Executive overview

Tracks planned and executed activities, execution rate, gaps, trends over time, critical regions and leading gap causes.

![Executive overview](docs/visao-executiva.png)

### Gap analysis

Investigates broad and detailed causes, channels, retail environments, tasks, gap concentration and gap rates by task.

![Gap analysis](docs/analise-gaps.png)

## Data model

The dimensional model separates five dimensions (`DimCalendario`, `DimLoja`, `DimEquipe`, `DimTarefa`, `DimMotivoGap`) and two fact tables (`FatoPlanejamento`, `FatoExecucao`). Planning and execution facts support comparisons across shared calendar, store and task dimensions; execution also includes team and gap reason.

![Data model](docs/modelo-dados.png)

## Measures and visual rules

Measures include planned, assessed and executed totals, total gaps, execution and gap rates, stores with gaps, assessed stores, percentage of stores with gaps, previous-month execution rate, percentage-point change, leading gap cause, critical region and critical task.

```DAX
Taxa de Execução =
DIVIDE([Total Executado], [Total Avaliado], 0)

Taxa de Gap =
DIVIDE([Total Gap], [Total Avaliado], 0)
```

The report uses filter context, CALCULATE, ALLSELECTED, RANKX, TOPN and DATEADD. Dynamic conditional formatting highlights critical results in red, attention in amber, neutral categories in gray and positive results in green.

## Dataset

The entirely synthetic dataset simulates approximately 100 stores, 30 field representatives, 10 supervisors, eight task types, 12 months and over 9,000 execution records. Patterns allow analysis across regions, channels, tasks and gap causes.

## Technologies

Power BI, Power Query, DAX, dimensional modeling, CSV, PBIP/PBIR, Git and GitHub.

## Repository and usage

- `data/`: dimension and fact CSV files.
- `dashboard/Retail Execution Analytics.pbix`: report for Power BI Desktop.
- `docs/`: dashboard and model images.
- `pbip/`: versionable Power BI project.

Open the PBIX in Power BI Desktop. To refresh from the CSV files, adjust local source paths in Power Query if necessary.

The project demonstrates how business rules, data preparation and analytical modeling support operational decisions.

## Author

Leonardo Santos — Business Intelligence and data analytics professional.
