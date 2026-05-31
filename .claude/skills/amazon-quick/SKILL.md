---
name: amazon-quick
description: >
  Expert guide for Amazon Quick (formerly QuickSight) — AWS generative AI-powered BI platform.
  Use for any question about Amazon Quick, QuickSight, Quick Sight, Amazon Q in QuickSight,
  Quick Flows, Quick Automate, Quick Apps, or Quick Index.
  Covers: parameters, controls, cascading filters, datasets, data sources, SPICE, visuals (30+ types),
  dashboards, calculated fields, row-level security (RLS), column-level security (CLS),
  embedding (SDK), custom actions, URL actions, generative BI, administration, IAM, and the Quick API.
  Trigger for: "create a parameter", "filter dashboard by URL", "set up RLS", "embed a dashboard",
  "SPICE refresh", "calculated field formula", "visual types", "cascading dropdown",
  "connect to Athena/Redshift/S3", "publish dashboard", "QuickSight API", "Topics for Q&A".
---

# Amazon Quick — Skill de Referência

## O que é o Amazon Quick?

Amazon Quick é a nova marca da AWS para sua plataforma abrangente de BI e análise com IA generativa. O QuickSight continua como **Amazon Quick Sight**, componente central da plataforma. A plataforma Quick inclui seis produtos integrados:

| Componente | Função |
|---|---|
| **Amazon Quick Sight** | Visualização interativa de dados, análises e dashboards (SPICE, embedding) |
| **Amazon Quick Flows** | Automação de fluxo de trabalho |
| **Amazon Quick Automate** | Otimização de processos |
| **Amazon Quick Index** | Descoberta e catalogação de dados |
| **Amazon Quick Research** | Análise abrangente assistida por IA |
| **Amazon Quick Apps** | Criação de aplicações web interativas |

> **Nota de nomenclatura**: A documentação oficial usa "Amazon Quick" como nome do produto e "Quick Sight" como o componente de BI. APIs, SDKs e integrações existentes do QuickSight continuam funcionando sem alterações.

---

## Reference Files — Quando Ler

Leia o arquivo relevante **antes de responder** sobre qualquer tópico da lista abaixo. Para perguntas que cruzam múltiplos domínios, leia todos os arquivos relevantes.

| Tópico | Arquivo |
|---|---|
| Parâmetros, controles, filtros por parâmetro, URL com parâmetros | `references/parameters.md` |
| Filtros (dataset e análise), filtros cruzados, cascading | `references/filters.md` |
| Conjuntos de dados, fontes de dados, SPICE, preparação | `references/datasets.md` |
| Tipos de visuais (catálogo completo), campos calculados, funções disponíveis | `references/visuals.md` |
| Análises e visuais: catálogo detalhado de 30+ tipos, drill-downs e hierarquias, custom actions (filter/navigation/URL), formatação (titles, tooltips, sheet tooltips, reference lines, conditional formatting, small multiples, colors, axes, labels, legends), ML Insights (anomaly detection, forecasting, autonarratives), layouts de sheet | `references/analyses-and-visuals.md` |
| Preparação de dados: nova experiência vs. legada, os 11 steps (Input, Calculated Columns, Change Data Type, Rename, Select, Append, Join, Aggregate, Filter, Pivot, Unpivot), Divergência, Composite Datasets, SPICE vs. Direct Query, limites, refresh, dataset parameters, geoespacial | `references/data-preparation.md` |
| Dashboards, compartilhamento, publicação | `references/dashboards.md` |
| Segurança: RLS, CLS, IAM, permissões | `references/security.md` |
| Embedding (SDK), embedded analytics | `references/embedding.md` |
| BI generativo, Amazon Q in Quick Sight, análises por linguagem natural | `references/generative-bi.md` |
| Administração, usuários, grupos, conta | `references/administration.md` |
| API Quick Sight, CLI, SDKs | `references/api.md` |

---

## Fluxo de trabalho padrão para responder perguntas

1. Identifique o(s) domínio(s) da pergunta.
2. Leia o(s) arquivo(s) reference relevantes.
3. Responda com instruções detalhadas passo a passo, incluindo caminhos de navegação na UI, limitações conhecidas e dicas práticas.
4. Quando houver múltiplas abordagens (ex: parâmetro vs. filtro direto), explique os trade-offs.
5. Inclua exemplos concretos (URLs, fórmulas de calculated fields, etc.) quando aplicável.

---

## Conceitos-chave transversais

### Hierarquia de objetos
```
Conta AWS
 └── Quick Sight (namespace)
      ├── Fontes de dados (Data Sources)
      │    └── Conjuntos de dados (Datasets)
      │         └── Análises (Analyses)
      │              ├── Visuais (Visuals)
      │              ├── Filtros (Filters)
      │              ├── Parâmetros (Parameters) + Controles (Controls)
      │              └── Campos calculados (Calculated Fields)
      └── Dashboards (publicados a partir de análises)
           └── Incorporação (Embedding)
```

### Personas de usuário
- **Reader** (Leitor): consome dashboards publicados; não cria análises
- **Author** (Autor): cria datasets, análises, dashboards; pode publicar
- **Admin** (Administrador): gerencia usuários, grupos, fontes de dados, custos

### SPICE
SPICE (Super-fast Parallel In-memory Calculation Engine) é o mecanismo em memória do Quick Sight. Dados importados no SPICE são mais rápidos que consultas diretas. Capacidade de SPICE é por usuário/conta e pode ser comprada separadamente.

---

## Links de referência rápida

- Documentação completa: `https://docs.aws.amazon.com/quick/latest/userguide/`
- API Reference: `https://docs.aws.amazon.com/quicksight/latest/APIReference/`
- Preços: `https://aws.amazon.com/quicksuite/pricing/`
- Acesso standalone: `https://quick.aws.com`
