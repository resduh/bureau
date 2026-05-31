# Filtros no Amazon Quick Sight

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/adding-a-filter.html

---

## Tipos de filtro e onde se aplicam

### Filtros de dataset
- Aplicados na criação/edição do dataset
- Afetam **todos** os usos do dataset (análises, dashboards, datasets derivados)
- São herdados por qualquer análise baseada nesse dataset

### Filtros de análise
- Aplicados na análise
- Afetam somente a análise específica (e os dashboards publicados a partir dela)
- Persistem em análises duplicadas
- Escopo configurável: visual único, sheet, cross-sheet, all applicable visuals

### Comportamento de múltiplos filtros
Todos os filtros habilitados são aplicados com **AND** (conjunção). Ex: `state = WA` AND `sales >= 500`. Cuidado para não criar filtros mutuamente exclusivos no mesmo campo.

---

## Criar um filtro em uma análise

Caminho: análise → ícone **Filter** → **+ Add filter** → selecionar campo → configurar condição

### Tipos de condição por tipo de dado

**String/Categoria:**
- Equal to / Not equal to
- Contains / Does not contain
- Starts with / Ends with
- Is null / Is not null
- Custom filter (com parâmetro)

**Número/Inteiro:**
- Equal to / Not equal to / Between
- Greater than / Less than / Greater than or equal to / Less than or equal to
- Is null / Is not null
- Top-Bottom filter

**Datetime:**
- Equal to / Not equal to / Between
- Before / After
- Is null / Is not null
- Date relative (hoje, semana, mês, trimestre, ano — atual, anterior, próximo)
- Top-Bottom filter

---

## Escopo de filtros em análises

| Escopo | Descrição |
|---|---|
| **Single visual** | Aplica apenas ao visual selecionado |
| **Single sheet** | Aplica a todos os visuais da sheet atual |
| **Cross-sheet** | Aplica a múltiplas sheets ou à análise inteira |
| **All applicable visuals** | Aplica a todos os visuais que usam o dataset filtrado |

### Cross-sheet filters e controls
Fonte: https://docs.aws.amazon.com/quick/latest/userguide/cross-sheet-filters.html

Após adicionar um filtro, altere seu escopo para "cross-sheet" para aplicá-lo a múltiplas sheets. Por padrão, aplica a todas as sheets da análise.

Se **Apply cross-datasets** estiver marcado, o filtro aplica a visuais de até **100 datasets diferentes** em todas as sheets no escopo do filtro.

Para customizar as sheets, clique no ícone **Cross-sheet** no filtro.

---

## Filtros cascading (encadeados)

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/use-a-cascading-filter.html

Filtros cascading fazem a seleção num controle pai filtrar as opções disponíveis no controle filho.

### Abordagens para criar filtros cascading

**Abordagem 1 — Dropdown de filtro (mais comum):**
1. Crie um parâmetro
2. Adicione um controle dropdown ao parâmetro
3. Crie um filtro customizado que usa o parâmetro
→ Para mais detalhes, veja `parameters.md`

**Abordagem 2 — Filtro cross-datasets (aplica sempre):**
- Crie ou edite um filtro
- Defina o escopo: Single visual, Single sheet ou Cross sheets

### Restrições do cascading
- Controles cascading devem ser vinculados a colunas do **mesmo dataset**
- O controle filho deve ser dropdown ou list
- O controle filho de parâmetro deve estar vinculado a uma coluna do dataset
- O controle filho de filtro deve estar vinculado a um filtro (não "specific values")

---

## One-click interactive filtering

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/quick-actions.html

Filtragem interativa com um clique: clique em um ponto de dado (ex: ponto de linha) e todos os outros visuais e insights da sheet são filtrados pelos campos mapeados.

**Configuração:**
1. Selecione um visual ou insight
2. Menu do visual → Add action → One-click filter

**Limitações:**
- Com múltiplos datasets: todos os campos alvo devem estar mapeados
- Somente uma ação pode ser ativada por clique direto no ponto de dado; outras ações ficam no menu de contexto (clique direito)

---

## Filter controls (controles de filtro)

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/filter-controls.html

Diferente de controles de parâmetro, controles de filtro são criados diretamente a partir de filtros (sem necessidade de parâmetro).

Caminho: análise → ícone **Filter** → selecionar filtro existente → **Add to sheet** → controle aparece no topo da sheet

### Estilos de controle de filtro
- Dropdown (single/multiselect)
- List (single/multiselect)
- Text field / Text field multiline
- Date-picker (com opção de Apply button para atrasar o reload de visuais)
- Slider (para campos numéricos)
- Relative date picker

### Apply button
Para controles de Calendar e Relative date picker, é possível adicionar um **Apply button** que atrasa o recarregamento dos visuais até que o usuário clique em Apply. Útil para evitar queries desnecessárias ao selecionar múltiplas datas.

Configuração: Format control pane → Control options → **Show an apply button**.

### Custom sort em controles de filtro
Por padrão, valores são ordenados alfabeticamente (A–Z). Customização:
- **Ascending / Descending** — para controles com valores específicos
- **Sort by control column** — para controles vinculados a campo de dataset
- **Sort by another field** — ordena por outro campo do mesmo dataset

> Custom sort não está disponível para colunas do tipo data. Para datas, use "sort by another field" com um campo de data relacionado.

---

## Filtros em datasets (Data Preparation)

Caminho: Datasets → selecionar dataset → **Edit** → seção **Filters**

- Filtros criados aqui afetam **todos** os recursos que usam o dataset
- Suportam os mesmos tipos de condição (string, número, datetime)
- Boas práticas: evite filtros muito restritivos no dataset que devem ser overridable por análises

---

## Filtros em embedded dashboards (runtime filtering)

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/embedding-runtime-filtering.html

Para dashboards embedded, é possível aplicar filtros programaticamente via Embedding SDK.

### Terminologia
- **FilterGroup**: grupo de filtros (filtros dentro do grupo são OR-ed entre si)
- **Filter**: filtro individual (category, numeric ou datetime)
- Filtros de grupos diferentes são AND-ed

### Pré-requisitos para runtime filtering
- Sheet ID (obtido via `getSheets()` no SDK)
- Dataset column identifier (obtido via `DescribeDashboardDefinition` API)

O FilterGroup deve ser escopado ao sheet ou visual embedded.

---

## Boas práticas de filtros

1. **Filtros no dataset**: use apenas para dados que **nunca** devem aparecer em nenhuma análise (ex: excluir registros de teste)
2. **Filtros na análise**: use para controle contextual por análise/dashboard
3. **Parâmetro + controle + filtro customizado**: abordagem recomendada para filtros interativos para usuários finais
4. **Cross-sheet**: prefira para filtros que devem ser consistentes em todo o dashboard
5. **Cuidado com filtros mutuamente exclusivos**: dois filtros no mesmo campo podem resultar em conjunto de dados vazio
