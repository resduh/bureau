# Tipos de Visual no Amazon Quick Sight

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/working-with-visual-types.html

---

## Conceitos fundamentais

### Medidas e Dimensões
- **Medida (Measure)**: valor numérico para cálculo, comparação e agregação (ex: custo do produto, contagem de IDs)
- **Dimensão (Dimension/Category)**: campo de texto ou data que representa itens ou atributos relacionados às medidas (ex: data de venda, fabricante do produto)
- Quick Sight identifica automaticamente o tipo pelo data type do campo
- Campos numéricos que são IDs (ex: CEP) devem ser definidos como string na preparação de dados, para que Quick Sight os trate como dimensão

### Limites de dashboard/análise
- **50 datasets** por dashboard
- **20 sheets** por dashboard
- **30 visual instances** por sheet (qualquer combinação de tipos)

### Limites de pontos de dados por visual

| Tipo de Visual | Campo de configuração | Padrão |
|---|---|---|
| Bar chart horizontal | Y-axis → Number of data points | 10.000 |
| Bar chart vertical | X-axis → Number of data points | 10.000 |
| Combo chart | X-axis → Number of data points | 2.500 |
| Heat map | Rows/Columns → Number displayed | 100 cada |
| Line chart | X-axis → Number of data points | 10.000 |
| Pie chart | Group/Color → Number of slices | 20 |
| Tree map | Group by → Number of squares | 100 |

Quando o limite é atingido, o título do visual exibe o número de pontos exibidos.

### Categoria "other"
- Agrega dados além do limite de pontos
- **Não aparece** em: scatter plots, heat maps, mapas, tabelas (tabular reports), KPIs, e line charts com data no eixo X
- Drill-down na categoria "other" **não é suportado**
- Para ocultar/exibir: menu do visual (ícone `v`) → **Hide "other" category** / **Show "other" category**

---

## Catálogo de tipos de visual

O Quick Sight suporta **mais de 30** tipos de visuais:

### Gráficos de barras e combinados
| Visual | Uso ideal |
|---|---|
| **Bar chart** (vertical/horizontal/stacked/grouped) | Comparação de categorias |
| **Combo chart** | Combina barras + linha no mesmo visual; útil para comparar magnitudes com tendências |
| **Box plot** | Distribuição e outliers |
| **Waterfall chart** | Contribuições positivas/negativas para um total (ex: variação de receita) |

### Gráficos de linha e área
| Visual | Uso ideal |
|---|---|
| **Line chart** | Tendências ao longo do tempo |
| **Combo chart** | Linhas + barras combinadas |

### Gráficos de proporção
| Visual | Uso ideal |
|---|---|
| **Pie chart** | Proporções de partes do todo (até 20 fatias por padrão) |
| **Donut chart** | Idem ao pie, com espaço central para KPI |
| **Funnel chart** | Taxas de conversão por estágio |
| **Tree map** | Hierarquia de proporções |

### Geoespacial
| Visual | Uso ideal |
|---|---|
| **Map** | Choropleth (preenchimento por região) |
| **Layer map** | Mapas com múltiplas camadas sobrepostas |
| **Point map** | Pontos georeferenciados (lat/long ou endereço) |

### Tabelas e pivô
| Visual | Uso ideal |
|---|---|
| **Pivot table** | Análise multidimensional com drill-down, totais e subtotais |
| **Table (tabular)** | Listagem de registros com ordenação e filtros |

### KPI e indicadores
| Visual | Uso ideal |
|---|---|
| **KPI** | Métrica principal com comparação a meta/período anterior |
| **Gauge chart** | Progresso em relação a um valor alvo |

### Distribuição e correlação
| Visual | Uso ideal |
|---|---|
| **Scatter plot** | Correlação entre dois eixos numéricos |
| **Heat map** | Matriz de intensidade (linha × coluna) |
| **Histogram** | Distribuição de frequência de valores numéricos |
| **Box plot** | Quartis, mediana, outliers |

### Especializados
| Visual | Uso ideal |
|---|---|
| **Radar chart** | Comparação de múltiplos atributos (teia de aranha) |
| **Sankey diagram** | Fluxo entre categorias |
| **Word cloud** | Frequência de termos textuais |
| **Small multiples** | Repetição de um visual para cada valor de uma dimensão |
| **AutoGraph** | Quick Sight escolhe automaticamente o melhor visual |
| **Highcharts** | Integração com Highcharts para visuais customizados avançados |
| **Custom visual content** | Embed de conteúdo customizado via URL |
| **Image component** | Imagem estática ou dinâmica |
| **Text box** | Texto estático ou dinâmico (suporta parâmetros) |

---

## Campos Calculados

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/adding-a-calculated-field-analysis.html

### Onde criar
1. **No dataset** (Data Preparation): campo calculado é persistido no dataset e disponível para todas as análises
2. **Na análise**: campo calculado existe somente naquela análise

Caminho (dataset): Dataset → Edit → **Add calculated field** (esquerda)
Caminho (análise): painel esquerdo → **Add** → **Add calculated field**; ou editar campo existente via clique direito

### Comportamento no SPICE
- Se o campo calculado opera em nível de linha e o dataset está no SPICE: Quick Sight **materializa** o resultado no SPICE
- Se o campo calculado usa função de agregação: Quick Sight retém a fórmula e executa no momento da geração da análise (campo calculado **não materializado**)

### Uso com parâmetros
- Parâmetros podem ser referenciados em campos calculados usando `${NomeParam}`
- **Parâmetros multivalorados não podem ser usados em campos calculados**

### Categorias de funções disponíveis
- **Aggregate**: sum, avg, count, countIf, sumIf, avgIf, min, max, median, percentile, stdev, var, etc.
- **Conditional**: ifelse, coalesce, nullif, isNull
- **Date**: addDateTime, dateDiff, truncDate, formatDate, epochDate, now
- **Math**: abs, ceiling, floor, round, sqrt, ln, log, power, exp
- **String**: concat, contains, startsWith, endsWith, left, right, mid, upper, lower, ltrim, rtrim, strlen, replace, split
- **Table calculations**: runningSum, runningAvg, runningMin, runningMax, difference, percentDifference, rank, denseRank, percentileRank
- **Lookup**: lookupValue (lookup em outro dataset)
- **Parse**: parseDate, parseInt, parseDecimal, parseJson
- **Geo**: geoBinKey (para binning geoespacial)

### Exemplos úteis

```
# Margem de lucro (%)
(sum({receita}) - sum({custo})) / sum({receita}) * 100

# Crescimento YoY
({vendas_atual} - {vendas_anterior}) / {vendas_anterior}

# Classificação condicional
ifelse({score} >= 90, "A", {score} >= 80, "B", {score} >= 70, "C", "D")

# Usar parâmetro em cálculo (what-if)
{unidades} * ${preco_param}

# Concatenar campos
concat({nome}, " ", {sobrenome})

# Running total (cálculo de tabela)
runningSum(sum({vendas}), [{data} ASC])
```

---

## Formatação de Visuais

Caminho: menu `v` no visual → **Format visual**

### Opções comuns
- Título do visual (pode incluir parâmetros via `${NomeParam}`)
- Cores e paletas de cores
- Rótulos de dados (data labels)
- Linhas de referência (reference lines)
- Eixos: escala, range, formato de números
- Legenda: posição, visibilidade
- Tooltip: campos adicionais no hover

### Small multiples
Permite criar uma grade de visuais, um para cada valor de uma dimensão. Configure o campo de "small multiples" no field well para particionar o visual.

---

## Insights automáticos (AutoML)

Quick Sight pode gerar insights automáticos usando ML:
- **Top mover**: quais categorias mais cresceram/diminuíram
- **Period-over-period**: comparação automática de períodos
- **Forecasting**: previsão baseada em série temporal (somente para dados de data)
- **Anomaly detection**: detecta pontos fora do padrão (não disponível para datasets com RLS)
- **Contribution analysis**: quais fatores mais contribuem para uma métrica

Caminho: análise → **+ Add** → **Add insight**; ou use Q para linguagem natural
