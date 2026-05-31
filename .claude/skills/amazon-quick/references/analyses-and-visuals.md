# Análises e Visuais no Amazon Quick Sight

Fontes:
- https://docs.aws.amazon.com/quick/latest/userguide/working-with-visual-types.html
- https://docs.aws.amazon.com/quick/latest/userguide/adding-drill-downs.html
- https://docs.aws.amazon.com/quick/latest/userguide/custom-actions.html
- https://docs.aws.amazon.com/quick/latest/userguide/formatting-a-visual.html
- https://docs.aws.amazon.com/quick/latest/userguide/conditional-formatting-for-visuals.html
- https://docs.aws.amazon.com/quick/latest/userguide/reference-lines.html
- https://docs.aws.amazon.com/quick/latest/userguide/small-multiples.html
- https://docs.aws.amazon.com/quick/latest/userguide/customizing-visual-tooltips.html
- https://docs.aws.amazon.com/quick/latest/userguide/customizing-a-visual-title.html
- https://docs.aws.amazon.com/quick/latest/userguide/making-data-driven-decisions-with-ml-in-quicksight.html

---

## Estrutura de uma Análise

Uma **análise** é o ambiente de criação no Quick Sight. Ela contém sheets, visuais, filtros, parâmetros e controles. Quando publicada, gera um **dashboard** (snapshot imutável para leitura).

### Limites gerais
| Recurso | Limite |
|---|---|
| Datasets por dashboard/análise | 50 |
| Sheets por dashboard/análise | 20 |
| Objetos de visualização por sheet | 30 (qualquer combinação de tipos) |
| Tooltip sheets por análise | 50 |
| Tipos de visual disponíveis | 30+ |

### Tipos de sheet
- **Interactive sheet**: sheet padrão, permite controles, filtros interativos, drill-down
- **Paginated report sheet**: layout de relatório paginado para exportação em PDF/Excel; não suporta sheet tooltips
- **Tooltip sheet**: sheet especial usada como tooltip avançado para um visual (free-form layout; máx 640×720px)

---

## Medidas e Dimensões

| Conceito | Descrição |
|---|---|
| **Measure (Medida)** | Campo numérico usado para cálculo, comparação e agregação (ex: custo, contagem de IDs) |
| **Dimension (Dimensão/Category)** | Campo de texto ou data que representa itens ou atributos relacionados às medidas (ex: data de venda, fabricante) |

Quick Sight identifica o tipo automaticamente pelo data type. Campos numéricos que funcionam como IDs (CEP, ID de cliente) devem ser convertidos para string na preparação de dados para serem tratados como dimensão.

É possível alterar se um campo é exibido como dimensão ou medida em cada análise individualmente, sem alterar o dataset.

---

## Catálogo Completo de Tipos de Visual

### AutoGraph
Quick Sight escolhe automaticamente o melhor tipo de visual com base nos campos adicionados. Boa opção para exploração rápida antes de decidir o tipo definitivo.

### Bar Charts (Gráficos de Barras)
Todos os subtipos suportam drill-down.

| Subtipo | Field wells principais | Uso |
|---|---|---|
| Vertical (agrupado) | X axis, Value, Group/Color | Comparação entre categorias |
| Horizontal (agrupado) | Y axis, Value, Group/Color | Comparação com rótulos longos |
| Vertical empilhado | X axis, Value, Group/Color | Composição de totais |
| Horizontal empilhado | Y axis, Value, Group/Color | Idem, horizontal |
| Vertical 100% empilhado | X axis, Value, Group/Color | Proporções dentro de um todo |
| Horizontal 100% empilhado | Y axis, Value, Group/Color | Idem, horizontal |

**Field wells de drill-down:** Y axis / X axis + Group/Color.

### Box Plot
Exibe a distribuição de dados: mínimo, máximo, mediana, 1º e 3º quartis, e outliers.

Field wells: Value (≥1 medida única obrigatória), Group/Color (opcional, suporta drill-down).

**Uso:** comparar distribuições entre categorias, identificar outliers e dispersão.

### Combo Chart
Combina barras e linhas no mesmo visual, com dois eixos Y (esquerdo e direito). Ideal para comparar grandezas em escalas diferentes.

Field wells: X axis (drill-down suportado), Bars (medidas para barras), Lines (medidas para linhas), Group/Color.

**Reference lines:** suportadas em barras e/ou linhas separadamente.

### Custom Visual Content
Embute conteúdo customizado via URL (iframe). Útil para integrar aplicações externas diretamente no dashboard.

### Donut Chart
Variante do pie chart com espaço central para exibir um KPI ou mérica total.

Field wells: Group/Color (dimensão), Value (medida).

### Funnel Chart
Exibe taxas de conversão por estágio (funil de vendas, processo de cadastro, etc.).

Field wells: Group (dimensão obrigatória), Value (medida).
Drill-down: Group/Color field well.

### Gauge Chart
Indica progresso em relação a um valor alvo, com arco colorido.

**Conditional formatting disponível:** cor do texto do valor primário e cor de foreground do arco.

Field wells: Value (medida), Target value (meta), Arc range min/max.

### Heat Map
Matriz de intensidade de cor (linhas × colunas). Identifica padrões e concentrações em dados bidimensionais.

Field wells: Rows, Columns, Values.
Drill-down: Rows e Columns.
Limite padrão: 100 linhas × 100 colunas (configurável).

### Highcharts
Integração com Highcharts para visuais customizados avançados. Requer conhecimento de JavaScript/Highcharts config.

### Histogram
Distribuição de frequência de valores numéricos em bins (intervalos). Mostra a forma da distribuição (normal, assimétrica, bimodal, etc.).

Field wells: Value (medida numérica), obrigatório.

### Image Component
Exibe imagem estática ou dinâmica (URL parametrizada). Útil para logos, fotos de produtos, etc.

### KPI
Exibe uma métrica principal com comparação a um período anterior ou meta.

Field wells: Value (medida principal), Comparison value (valor de comparação), Trend group (dimensão para mini-tendência, suporta drill-down).

**Conditional formatting disponível:** valor primário e barra de progresso.

### Layer Map
Mapa com múltiplas camadas sobrepostas (ex: pontos sobre choropleth). Permite combinar diferentes tipos de dados geoespaciais.

### Line Chart
Tendências ao longo do tempo. Suporta dual-axis (dois eixos Y) para comparar métricas de escalas diferentes.

Field wells: X axis (drill-down), Value (medidas), Color (dimensão para múltiplas linhas).

**Dica dual-axis:** arraste duas medidas para o field well Value; o segundo eixo aparece automaticamente.

**Stacked area line chart:** para simplificar, reduza o step size do eixo Y para remover os números e focar nas relações.

### Geospatial Charts (Maps)
Choropleth (mapa de preenchimento por região) com suporte a lat/long e componentes geográficos nomeados (país, estado, cidade, CEP).

Field wells: Geospatial (campo geoespacial, suporta drill-down), Color (medida para intensidade), Size (medida para tamanho de ponto, em point maps).

**Nota:** não disponível em todas as regiões AWS (China não suportada).

### Pie Chart
Proporções do todo. Máximo de 20 fatias por padrão (configurável).

Field wells: Group/Color (dimensão, drill-down), Value (medida).

**Dica:** para evitar a categoria "other", reduza o número de fatias ou use um filtro para mostrar apenas os top N.

### Pivot Table
Análise multidimensional com linhas, colunas, valores e subtotais/totais configuráveis.

Field wells: Rows, Columns, Values.

**Conditional formatting disponível:** cor de texto, cor de fundo e ícones nos valores.

**Drill-down:** NÃO suportado em pivot tables (nem em tabelas simples).

**Recursos exclusivos:** totais e subtotais por linha e coluna, ordenação por múltiplos campos, formatação condicional em values/subtotals/totals.

### Radar Chart
Gráfico de teia de aranha para comparar múltiplos atributos de uma mesma entidade.

Field wells: Category, Value (múltiplas medidas), Color.

### Sankey Diagram
Fluxo entre categorias, mostrando volume transferido de um nó para outro.

Field wells: Source, Destination, Weight.

**Nota:** não suporta sheet tooltips.

### Scatter Plot
Correlação entre dois eixos numéricos. Identifica agrupamentos, outliers e relações entre variáveis.

Field wells: X axis (medida), Y axis (medida), Group/Color (drill-down), Size (medida opcional).

**Nota:** "other" category não aparece em scatter plots.

### Table (Tabular)
Listagem de registros com ordenação e filtros. Suporta data bars e sparklines embutidos nas células.

Field wells: Group by, Values.

**Conditional formatting disponível:** cor de texto, cor de fundo, ícones por valor; formatação de linha inteira.

**Drill-down:** NÃO suportado.

**Recursos:** data bars (barras de progresso embutidas nas células numéricas), sparklines (mini-gráficos de linha por célula).

### Text Box
Texto estático ou dinâmico. Suporta parâmetros via `${NomeParam}` para títulos e descrições dinâmicas.

### Tree Map
Hierarquia de proporções com retângulos aninhados. Até 100 quadrados por padrão.

Field wells: Group by (drill-down), Size (medida), Color (medida opcional).

### Waterfall Chart
Contribuições positivas e negativas para um total acumulado. Frequentemente usado para dados financeiros (receita bruta → receita líquida) ou variações período a período.

Field wells: Category (dimensão), Value (medida). Drill-down: Group/Color.

### Word Cloud
Frequência de termos textuais visualizada por tamanho de fonte. Boa para análise exploratória de dados categóricos.

Field wells: Group by (dimensão, drill-down), Size (medida opcional).

**Dica:** para evitar a categoria "other", formate o visual e oculte-a.

---

## Display Limits e Categoria "Other"

Todos os tipos de visual limitam o número de pontos de dados exibidos para manter a legibilidade.

### Limites padrão por tipo de visual

| Tipo de Visual | Onde configurar | Padrão |
|---|---|---|
| Bar chart horizontal | Y-axis → Number of data points | 10.000 |
| Bar chart vertical | X-axis → Number of data points | 10.000 |
| Combo chart | X-axis → Number of data points | 2.500 |
| Heat map | Rows e Columns → Number displayed | 100 cada |
| Line chart | X-axis → Number of data points | 10.000 |
| Pie chart | Group/Color → Number of slices | 20 |
| Tree map | Group by → Number of squares | 100 |

Para alterar: menu `v` do visual → **Format visual** → configurar no field well correspondente.

### Comportamento da categoria "Other"
- Agrega **todos os dados além do limite** em uma única barra/fatia "Other"
- **Não aparece** em: scatter plots, heat maps, maps, tabelas, KPIs, line charts com data no eixo X
- **Drill-down na categoria "other" não é suportado**
- Para ocultar/exibir: menu `v` do visual → **Hide "other" category** / **Show "other" category**

---

## Drill-downs e Hierarquias

Drill-down permite navegar entre níveis de uma hierarquia diretamente no visual (ex: país → estado → cidade).

### Visuais que suportam drill-down

| Tipo de Visual | Field wells com drill-down |
|---|---|
| Bar charts (horizontal) | Y axis e Group/Color |
| Bar charts (vertical) | X axis e Group/Color |
| Combo charts | X axis e Group/Color |
| Geospatial charts | Geospatial e Color |
| Heat map | Rows e Columns |
| KPIs | Trend Group |
| Line charts | X axis e Color |
| Pie chart | Group/Color |
| Scatter plot | Group/Color |
| Tree map | Group by |
| **Pivot table** | ❌ NÃO suportado |
| **Table** | ❌ NÃO suportado |

### Como adicionar drill-down manualmente

1. Abra a análise e selecione o visual
2. Arraste um campo para o field well de drill-down
3. Certifique-se de que o label do campo arrastado diz **"Add drill-down layer"**
4. Posicione o campo acima ou abaixo dos existentes de acordo com a hierarquia desejada
5. Repita para adicionar mais níveis

**Hierarquias automáticas:**
- **Datas**: drill-down automático por granularidade (ano → trimestre → mês → dia → hora)
- **Geoespacial**: drill-down automático quando a hierarquia geoespacial é definida no dataset

### Como usar drill-down no visual
- Clique em um elemento do visual (barra, ponto, linha) → **Drill down to `<nível inferior>`** ou **Drill up to `<nível superior>`**
- Ao fazer drill-down, os dados são automaticamente filtrados pelo valor selecionado no nível atual

---

## Custom Actions (Ações Customizadas)

Custom actions são interatividades configuradas em visuais ou insights que respondem a cliques do usuário.

### Tipos de ação e quando usar

| Ação a executar | Tipo de ação |
|---|---|
| Adicionar filtro interativo (incluindo one-click filters) | Filter action |
| Abrir outra sheet no mesmo dashboard | Navigation action |
| Abrir sheet em dashboard diferente (mesma conta AWS) | URL action |
| Abrir uma URL (https, http) | URL action |
| Enviar e-mail (mailto) | URL action |

**Onde criar:** análise aberta → menu `v` do visual → **Menu options** → **Actions**

### Atributos comuns a todas as ações

**Action name** — nome descritivo exibido no menu de contexto (botão direito). Para nome dinâmico, use variáveis entre `<< >>`:
- Parâmetros: `<<$parameterName>>`
- Campos: `<<fieldName>>`

**Activation** — como a ação é acionada:
- **Select**: clique direto (left-click) no ponto de dado
- **Menu option**: aparece no menu de contexto (right-click). Navigation actions e URL actions ficam no meio do menu, acima das opções de cor

> Apenas uma ação **Select** pode ser ativada por clique direto num ponto; as demais ficam no menu de contexto. Ações de menu também aparecem na legenda do visual.

### Filter Action — detalhes

Cria um filtro interativo que se propaga para outros visuais na sheet (cascading filter).

- **Filter scope**: campos a filtrar
  - `All fields` (padrão): filtra em todos os campos
  - `Select fields`: escolha quais campos filtrar
- **Target visuals**: visuais que recebem o filtro
  - `All visuals` (padrão): aplica a todos os visuais da sheet
  - `Select visuals`: escolha os visuais alvo

> Uma Filter action exige **pelo menos um visual alvo**. Para filtrar apenas o visual atual, use um filtro regular (ícone Filter à esquerda).

### Navigation Action — detalhes

Navega para outra sheet dentro do mesmo dashboard.

- **Target sheet**: a sheet de destino
- **Parameters**: parâmetros a enviar para a sheet de destino (use o ícone `+` para adicionar parâmetros existentes). Pode enviar: todos os valores, valores customizados ou campos específicos

### URL Action — detalhes

Abre uma URL, podendo ser deep link para outra aplicação ou outro dashboard.

- **URL**: suporta `https://`, `http://`, `mailto:`. Use `+` para inserir variáveis (campos e parâmetros) na URL
- **Open in**: `New browser tab`, `Same browser tab`, `New browser window`
- Para passar valores de campo: use `<<fieldName>>` na URL
- Para passar parâmetros: use `<<$parameterName>>` na URL

**Drill-through entre dashboards:**
```
https://us-east-1.quicksight.aws.amazon.com/sn/dashboards/<dashboardId>#p.Region=<<Region>>&p.Year=<<Year>>
```

> Para uma custom action funcionar, **todo campo e parâmetro referenciado deve estar ativo no visual**. Remover um campo usado por uma action a quebra silenciosamente.

### Como consertar actions quebradas

Caminho: **Actions** → action com erro → **Edit**

- **Filter action**: altere Filter scope para `All fields` ou adicione os campos ausentes de volta ao visual
- **URL action**: verifique variáveis `<<CAMPO_OU_$PARAMETRO>>` e remova as ausentes via ícone `+`
- **Navigation action**: siga a mensagem de erro para identificar o tipo de mudança que causou o problema

---

## Formatação de Visuais

Acesso: menu `v` do visual (canto superior direito) → **Format visual** → Properties pane

### Títulos e Subtítulos

Caminho: Properties pane → **Display settings**

- **Título**: até 120 caracteres (incluindo espaços)
- **Subtítulo**: até 500 caracteres
- Suporte a rich text: negrito, itálico, sublinhado, cor, tamanho, alinhamento
- **Parâmetros em títulos**: adicione parâmetros existentes pela lista em **Parameters** — o valor atual do parâmetro aparece dinamicamente
- **Hyperlinks em títulos**: selecione texto → ícone de link → insira URL (pode incluir parâmetros via `+`) → escolha `Same tab` ou `New tab`
- **Alt text**: texto alternativo para acessibilidade

### Tooltips

Caminho: Properties pane → **Tooltip** (ou **Interactions → Tooltip**)

**Tipos de tooltip:**

| Tipo | Descrição |
|---|---|
| **Basic tooltip** | Exibe os campos do field well automaticamente |
| **Detailed tooltip** | Personalizado: adicione até 10 campos, labels customizados, aggregations |
| **Sheet tooltip** | Uma sheet completa (free-form) como tooltip — visuais, texto, imagens filtrados pelo ponto de dado |

**Detailed tooltip — configuração:**
- **Use primary value as title**: usa o valor do campo primário como título do tooltip
- **Show aggregations**: exibe a função de agregação dos campos
- **Add field**: adiciona campo com label customizado e agregação específica
- Reordenar campos: menu três pontos `...` → Move up / Move down
- Remover campo: menu `...` → Hide
- Máximo: **10 campos por tooltip**

**Sheet tooltip — características:**
- Disponível apenas em **interactive sheets** (não em paginated reports)
- A tooltip sheet herda todos os filtros do visual fonte + adiciona filtro do ponto de dado específico
- Layout: **free-form apenas**
- Limites: 5 visuais + 5 text boxes + 5 imagens por tooltip sheet; tamanho máx 640×720px
- Não suportado em: Sankey, Waterfall, KPI, Radar, Word Cloud, Custom content, Highcharts
- Uma tooltip sheet pode ser reutilizada em múltiplos visuais
- Switching entre tipos (basic/detailed/sheet) preserva o trabalho da tooltip sheet

### Reference Lines (Linhas de Referência)

Disponíveis em: **Bar charts, Line charts, Combo charts**.

Caminho: Properties pane → **Reference lines** → **ADD NEW LINE**

**Tipos:**
- **Constant line**: posição fixa baseada em um valor que você especifica (não precisa ser um campo)
- **Calculated line**: posição calculada com base em uma função sobre um campo do dataset

**Configuração de linha calculada:**
- **Column**: campo do dataset (não precisa estar nos field wells)
- **Aggregated as**: agregação sobre a coluna (sum, avg, min, max, count, etc.)
- **Calculate**: função adicional (average, min, max, percentile)
- **Percentile value**: de 1 a 100 (apenas se Calculate = Percentile)
- **Chart type**: (apenas combo) Bars ou Lines

**Estilo da linha:**
- Pattern: Dashed, Dotted, Solid
- Color: cor personalizada

**Label da linha:**
- Type: `Value only`, `Custom text`, `Custom text and value`, `No label`
- Position: combinações de left, middle, right, above, below
- Value format: Same as value, Show as (number/currency/percent), Format
- Font size e Color customizáveis

> Calculated reference lines **não são suportadas** em gráficos 100% empilhados.

### Conditional Formatting (Formatação Condicional)

Disponível em: **Gauge charts, KPIs, Pivot tables, Tables**.

Caminho: menu `v` do visual → **Conditional formatting**

**Para Tables**: campos (dimensões ou medidas), incluindo opção de formatar a **linha inteira** (Apply on top)

**Para Pivot tables**: apenas measures do field well Values; pode aplicar em Values, Subtotals e Totals

**Para KPIs**: valor primário e/ou barra de progresso

**Para Gauge charts**: valor primário e/ou cor de foreground do arco

**Tipos de formatação disponíveis:**

#### Background Color
- **Solid**: cor sólida baseada em condição (ex: vermelho se < 0)
- **Gradient**: cor varia em gradiente entre mínimo e máximo do campo; 3 presets: blue, red-green, red-yellow-green; personalizável com min/mid/max customizados

Configuração:
- Format field based on: campo a avaliar
- Aggregation: agregação aplicada
- Condition: operador de comparação
- Value: valor de referência
- Color: cor a aplicar

#### Text Color
Mesmas opções de configuração do Background Color (sem suporte a gradiente).

#### Icons
- **Icon set**: conjunto predefinido de ícones aplicado automaticamente ao campo
- **Reverse colors**: inverte as cores dos ícones
- **Custom conditions**: condições personalizadas por ícone
- **Show icon only**: substitui o valor pelo ícone
- **Unicode personalizado**: use qualquer emoji/símbolo Unicode como ícone

### Small Multiples

Exibe um visual repetido para cada valor de uma dimensão, lado a lado numa grade.

**Visuais suportados:** Line charts, Bar charts, Pie charts.

**Como ativar:** arraste um campo para o field well **Small multiples** no visual.

**Formatação** (Properties → Format visual):
- **Layout**: Visible rows, Visible columns, Number of panels
- **Panel title options**: font size/color/weight, text alignment
- **Panel order options**: espessura, estilo e cor da linha de separação
- **Panel gutter**: espaçamento entre painéis
- **Panel background**: cor de fundo dos painéis

> Para ver todos os painéis de uma vez, **aumente o container** que os contém na sheet.

### Colors

Caminho: Properties pane → **Colors**

- Alterar paleta de cores do visual
- Atribuir cor específica a um valor de dimensão (ex: "Electronics" = azul sempre)
- **Field-level coloring**: colore campos específicos independentemente

### Axes e Grid Lines

Caminho: Properties pane → **X-axis** ou **Y-axis**

- Mostrar/ocultar eixos
- Range: auto ou manual (min/max)
- Scale: linear ou log
- Grid lines: mostrar/ocultar
- Step size: intervalo entre marcações

### Labels (Rótulos de Dados)

Caminho: Properties pane → **Data labels**

- Mostrar/ocultar valores sobre barras, pontos, fatias
- Posição: inside, outside, auto
- Font size e cor

### Legends (Legendas)

Caminho: Properties pane → **Legend**

- Mostrar/ocultar legenda
- Posição: right, bottom, top, left

### Missing Data

Caminho: Properties pane → **Missing data**

Opções para line charts e combo charts:
- Show as zero
- Show as gap (lacuna na linha)
- Show as interpolated

### Line and Marker Styling (Line charts)

Caminho: Properties pane → **Line style**

- Espessura da linha
- Estilo: solid, dashed, dotted
- Marcadores: shape (circle, square, triangle, etc.), visibilidade

---

## ML Insights (Enterprise Edition)

Quick Sight Enterprise Edition oferece três funcionalidades de ML integradas nativamente.

### Anomaly Detection (Detecção de Anomalias)

Identifica outliers e seus contribuidores. Responde: **"O que aconteceu que não costuma acontecer?"**

**Algoritmo:** Random Cut Forest (Amazon)

**Como adicionar:**
1. Análise → toolbar → **Insights** → **Add** → **Anomaly detection**
2. Configure o insight widget com os fields desejados

**Configuração:**
- **Value**: a métrica a monitorar
- **Categories**: dimensões para segmentar a análise (máx 5 dimensões, sem campos calculados)
- **Contribution analysis**: detecta os key drivers de cada anomalia (campos que mais contribuíram para a mudança)
- **Severity**: Low, Medium, High, Very High — define o limiar de inclusão das anomalias
- **Run now**: executa a detecção manualmente; pode levar minutos a horas dependendo do volume de dados

**Limitações:**
- Não disponível na região eu-central-2 (Europe Zurich)
- Não disponível em datasets com **RLS**
- Não pode ser combinado com outra computação no mesmo insight
- Pricing por número de métricas processadas/mês

**Diferença entre anomaly detection e forecasting:**
- Anomaly detection: estabelece o padrão conhecido e identifica desvios dele
- Forecasting: exclui pontos anômalos e extrapola o padrão estabelecido para o futuro

### Forecasting (Previsão)

Prevê métricas futuras com base em séries temporais históricas. Responde: **"Se as coisas continuarem como estão, o que acontece no futuro?"**

**Algoritmo:** Random Cut Forest com detecção automática de sazonalidade e tendências.

**Como adicionar:**
1. Análise → **Insights** → **Add** → **Forecasting**
2. Ou clique em **Forecast** diretamente num visual de linha onde Quick Sight já detectou potencial de previsão

**Recursos automáticos:**
- Detecção de sazonalidade
- Exclusão automática de outliers
- Imputação de valores ausentes

**What-if analysis:** interaja com os parâmetros do modelo para simular cenários alternativos.

### Autonarratives (Narrativas Automáticas)

Gera texto em linguagem natural explicando os dados, inserido diretamente no dashboard.

**Como adicionar:**
1. Análise → **Insights** → **Add** → selecione uma narrativa sugerida da lista

**Customização:**
- Use **computações** (aggregations, forecasting, anomaly outputs) para construir frases dinâmicas
- Adicione texto livre entre as computações
- Parâmetros de output dos insights ficam na aba **Computations** do painel direito
- Clique uma vez no output parameter para adicioná-lo à narrativa (dois cliques = duplicado)
- Suporte a conditional formatting dentro da narrativa (negrito, cor, etc.)

**Caso de uso:** substituir reuniões de status ou e-mails de análise por narrativas automáticas embutidas no dashboard.

---

## Layouts de Sheet

### Tiled Layout (padrão)
- Visuais organizados em grade com snapping
- Redimensionamento em incrementos fixos

### Free-form Layout
- Posicionamento livre em pixel
- Permite sobreposição de visuais
- Suporta menus de contexto e on-visual menu configuráveis:
  - **Context menu**: abre no clique em ponto de dado (Focus, Exclude, Drill-down)
  - **On-visual menu**: ícone no canto superior direito (Properties pane, Maximize, Menu options, Anomaly insight)
  - Possível desabilitar ambos via **Interactions** pane

---

## Paginated Reports

Sheets configuradas como **paginated report** permitem:
- Exportação em PDF com paginação correta
- Exportação em Excel
- Layout otimizado para impressão

**Limitações:**
- Não suportam sheet tooltips
- Não suportam todos os tipos de visual interativo
- Controles/filtros podem ter comportamento diferente

---

## Boas Práticas para Análises e Visuais

1. **Escolha o visual pelo objetivo**: comparação → bar chart; tendência → line chart; proporção → pie/donut; correlação → scatter; hierarquia financeira → waterfall; ranking multi-atributo → radar
2. **Drill-downs para profundidade sem complexidade**: substitua múltiplas sheets por um visual com hierarquia de drill-down
3. **Small multiples para comparações facetadas**: evite criar 10 visuais separados quando small multiples resolve com um
4. **Reference lines para contexto**: adicione linhas de meta, média ou limiar para dar contexto imediato ao usuário
5. **Conditional formatting para alertas visuais**: use cores de fundo + ícones em tabelas e KPIs para destacar valores críticos sem precisar de narrativa textual
6. **Custom actions para navegação**: use URL actions para drill-through entre dashboards passando parâmetros no fragmento da URL
7. **Sheet tooltips para contexto rico**: substitua múltiplas sheets de detalhe por sheet tooltips quando o contexto secundário é acessado com baixa frequência
8. **Titles dinâmicos**: use parâmetros em títulos (`${NomeParam}`) para deixar claro qual filtro está aplicado — melhora muito a experiência do usuário de dashboard
9. **Anomaly detection com contribution analysis**: sempre adicione contribution analysis ao configurar anomaly detection para diagnosticar causas automaticamente
10. **Evite "other" em visuais de destaque**: configure o número de pontos exibidos ou adicione filtros para que a categoria "other" não apareça em visuais de destaque de apresentações
