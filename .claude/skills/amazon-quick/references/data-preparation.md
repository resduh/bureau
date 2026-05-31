# Preparação de Dados no Amazon Quick Sight (Nova Experiência)

Fontes:
- https://docs.aws.amazon.com/quick/latest/userguide/data-prep-experience-new.html
- https://docs.aws.amazon.com/quick/latest/userguide/data-prep-components.html
- https://docs.aws.amazon.com/quick/latest/userguide/data-prep-steps.html
- https://docs.aws.amazon.com/quick/latest/userguide/advanced-workflow-capabilities.html
- https://docs.aws.amazon.com/quick/latest/userguide/spice-only-features.html
- https://docs.aws.amazon.com/quick/latest/userguide/switching-between-data-prep-experiences.html
- https://docs.aws.amazon.com/quick/latest/userguide/unsupported-features.html
- https://docs.aws.amazon.com/quick/latest/userguide/data-preparation-limits.html
- https://docs.aws.amazon.com/quick/latest/userguide/ingestion-behavior-changes.html
- https://docs.aws.amazon.com/quick/latest/userguide/new-data-prep-faqs.html
- https://docs.aws.amazon.com/quick/latest/userguide/dataset-parameters.html
- https://docs.aws.amazon.com/quick/latest/userguide/geospatial-data-prep.html
- https://docs.aws.amazon.com/quick/latest/userguide/refreshing-data.html

---

## Nova Experiência vs. Experiência Legada

A nova experiência de preparação de dados foi lançada em **outubro de 2025**. Todo dataset criado após essa data usa a nova experiência por padrão. Datasets criados antes permanecem na experiência legada.

### Comparativo

| Aspecto | Nova Experiência | Legada |
|---|---|---|
| Interface | Visual, drag-and-drop, fluxo sequencial de steps | Tabular, edição inline de campos |
| Steps disponíveis | 11 tipos (Input, Calculated Columns, Change Data Type, Rename, Select, Append, Join, Aggregate, Filter, Pivot, Unpivot) | Transformações inline menos explícitas |
| Divergência | ✅ Até 5 caminhos paralelos | ❌ Não suportado |
| Append | ✅ (SPICE) | ❌ |
| Aggregate | ✅ (SPICE) | ❌ |
| Pivot / Unpivot | ✅ (SPICE) | ❌ |
| Composite Datasets | ✅ Até 10 níveis | ✅ |
| Geospatial data types | ❌ (ainda não suportado) | ✅ |
| Dataset parameters | ❌ (apenas legada) | ✅ |
| Column folders | ❌ (apenas legada) | ✅ |
| Column descriptions | ❌ (apenas legada) | ✅ |
| Salesforce / Google Sheets | ❌ (redireciona auto para legada) | ✅ |
| ELF/CLF / Zip/GZip no S3 | ❌ | ✅ |
| Conversão de experiência após publicação | ❌ One-way: nova → legada não é possível após salvar | N/A |

### Regra de ouro sobre conversão
> Se um dataset for **salvo e publicado** na nova experiência, **não é possível voltar para a legada**. A conversão é **unidirecional**. Para usar a experiência legada, é necessário criar um novo dataset do zero.

### Quando usar a experiência legada
- Fontes: Salesforce, Google Sheets, S3 Analytics, ELF/CLF, Zip/GZip no S3
- Precisa de dataset parameters (Direct Query)
- Precisa de geospatial data types
- Precisa de column folders ou column descriptions
- Dataset pai já existe na experiência legada (pai e filho devem estar na mesma experiência)

---

## Componentes da Interface

### Workflow
Representa a sequência completa de steps de transformação, do estado bruto ao dataset final. Cada workflow deve convergir para **uma única tabela de saída**. Pode ter múltiplos paths via Divergência, mas todos precisam ser recombinados via Join ou Append.

### Transformation
Operação específica que altera estrutura, formato ou conteúdo dos dados. Cada transformation é implementada como um step dentro do workflow.

### Step
Coleção de transformações **do mesmo tipo** dentro do workflow. Um único step do tipo Rename pode renomear múltiplas colunas. Um step do tipo Filter pode conter múltiplas condições — todos gerenciados como uma unidade.

**Exceção:** Steps Join e Append aceitam exatamente **dois inputs** por step. Para combinar mais de duas tabelas, encadeie múltiplos steps de Join/Append.

Para renomear ou deletar um step: selecione o step → menu de três pontos (⋮).

### Connector
Seta que conecta dois steps indicando a direção do fluxo.
- **Deletar connector**: selecionar a seta → tecla Delete
- **Inserir step entre dois existentes**: delete o connector → adicione o novo step → reconecte arrastando o mouse entre os steps

### Configuration Pane
Painel interativo onde você define os parâmetros de cada step. Ao selecionar um step, o Configuration Pane exibe as opções específicas para aquele tipo de transformação. Interface point-and-click — sem necessidade de SQL.

### Preview Pane
Exibe uma amostra em tempo real dos dados após aplicar a transformação do step selecionado. Atualiza dinamicamente conforme você modifica as configurações, permitindo validação imediata antes de prosseguir.

---

## Os 11 Tipos de Step (Detalhado)

### 1. Input
Inicia o workflow selecionando e importando dados de uma ou mais fontes.

**Opções de entrada:**
- **Add Dataset**: usa um dataset Quick Sight existente como fonte (composite dataset)
- **Add Data Source**: conecta diretamente a banco de dados (Redshift, Athena, RDS, etc.) selecionando objetos específicos e informando parâmetros de conexão
- **Add File Upload**: importa arquivo local (CSV, TSV, Excel, JSON)

**Comportamento:**
- Não requer configuração — o Preview Pane exibe os dados importados com metadados (detalhes da conexão, nome da tabela, metadados de colunas)
- Múltiplos steps de Input podem existir no mesmo workflow
- Steps de Input podem ser adicionados em qualquer ponto do workflow

---

### 2. Add Calculated Columns
Cria novas colunas usando expressões row-level baseadas em colunas existentes.

**Configuração (Configuration Pane):**
1. Nomeie a nova coluna calculada
2. Construa a expressão usando o editor de cálculo (suporta funções e operadores row-level)
3. Salve o cálculo
4. Visualize os resultados no Preview Pane
5. Adicione mais colunas calculadas se necessário

**Funções suportadas:** apenas **funções escalares (row-level)**:
- `ifelse(condição, valor_se_verdadeiro, valor_se_falso)`
- `round(número, casas_decimais)`
- `concat(string1, string2, ...)`
- `upper(string)` / `lower(string)`
- `left(string, n)` / `right(string, n)` / `mid(string, inicio, tamanho)`
- `strlen(string)`
- `replace(string, old, new)`
- `split(string, delimitador, posição)`
- `ltrim(string)` / `rtrim(string)`
- `contains(string, substring)`
- `startsWith(string, prefixo)` / `endsWith(string, sufixo)`
- `abs(número)` / `ceiling(número)` / `floor(número)`
- `sqrt(número)` / `ln(número)` / `log(número, base)` / `power(base, exp)` / `exp(número)`
- `formatDate(data, formato)` / `parseDate(string, formato)`
- `addDateTime(quantidade, unidade, data)`
- `dateDiff(data1, data2, unidade)`
- `truncDate(unidade, data)`
- `epochDate(timestamp)`
- `now()`
- `isNull(valor)` / `coalesce(val1, val2, ...)`
- `nullif(val1, val2)`

> **Importante:** Funções de **agregação** (sum, avg, count, etc.) **não são suportadas** neste step. Para agregar, use o step **Aggregate**.

**Comportamento no SPICE:**
Colunas calculadas row-level são **materializadas** no SPICE como colunas padrão, disponíveis em steps subsequentes.

---

### 3. Change Data Type
Converte o tipo de dado de uma ou mais colunas.

**Tipos abstratos do Quick Sight (mapeamento automático):**

| Tipo Quick Sight | Tipos de fonte mapeados automaticamente |
|---|---|
| `string` | varchar, char, text, nvarchar, nchar, etc. |
| `integer` | tinyint, smallint, int, bigint, etc. |
| `decimal` | float, double, numeric, real, etc. |
| `date` | date, datetime, timestamp, timestamptz, etc. |

Quick Sight abstrai a complexidade: você trabalha apenas com 4 tipos, e ele cuida das conversões internas ao interagir com diferentes fontes.

**Configuração:**
1. Selecione a coluna a converter
2. Escolha o tipo de destino (`string`, `integer`, `decimal` ou `date`)
3. Para conversões para `date`: especifique configurações de formato e visualize os resultados com base nos formatos de entrada
4. Adicione mais colunas para converter no mesmo step

**Dica:** converta o tipo de múltiplas colunas em um único step para eficiência.

**Comportamento no SPICE:** todas as mudanças de tipo são materializadas nos dados importados.

---

### 4. Rename Columns
Renomeia colunas para nomes mais descritivos, amigáveis ao usuário final ou alinhados às convenções da organização.

**Configuração:**
1. Selecione a coluna a renomear
2. Digite o novo nome
3. Adicione mais colunas para renomear no mesmo step

**Regra:** todos os nomes de colunas devem ser **únicos** dentro do dataset.

**Dica prática:** após um step de Join que gera colunas com nomes auto-resolvidos (ex: `column_1`, `column_2`), adicione um step Rename para torná-las legíveis.

---

### 5. Select Columns
Inclui, exclui e reordena colunas para otimizar a estrutura do dataset.

**Configuração:**
1. Escolha as colunas específicas a incluir no output
2. Selecione as colunas na ordem desejada (a ordem de seleção define a sequência das colunas)
3. Use **Select All** para incluir as colunas restantes na ordem original
4. Colunas não selecionadas são excluídas dos steps subsequentes

**Comportamentos importantes:**
- Colunas aparecem no output **na ordem em que foram selecionadas**
- **Select All** preserva a sequência original das colunas restantes
- Remover colunas aqui **não as recupera** em steps posteriores — use com cuidado

---

### 6. Append
Combina verticalmente duas tabelas (equivalente a SQL `UNION ALL`). Empilha linhas de duas tabelas numa única tabela de saída.

**Compatibilidade:** SPICE **apenas** (não disponível em Direct Query).

**Configuração:**
1. Selecione as duas tabelas de input a combinar
2. Revise a sequência de colunas do output
3. Examine quais colunas existem em ambas as tabelas vs. em apenas uma

**Comportamentos:**
- Corresponde colunas **pelo nome**, não pela posição — tabelas com ordens diferentes são combinadas corretamente
- Retém **todas as linhas de ambas as tabelas**, incluindo duplicatas (é UNION ALL, não UNION DISTINCT)
- Suporta tabelas com números **diferentes de colunas**
- Ordem das colunas no output: colunas da Tabela 1 primeiro (na sequência da Tabela 1), depois as colunas exclusivas da Tabela 2
- Mostra indicadores de origem para todas as colunas

**Boas práticas:**
- Use um step Rename **antes** do Append quando as colunas a combinar têm nomes diferentes
- Para combinar mais de duas tabelas: encadeie Append steps adicionais
- Para combinar tabelas com esquemas completamente diferentes, considere usar Join com uma coluna artificial de correspondência

---

### 7. Join
Combina horizontalmente dados de duas tabelas com base em valores correspondentes em colunas especificadas.

**Tipos de Join suportados:**
- **Inner Join**: retorna apenas linhas com correspondência em ambas as tabelas
- **Left Outer Join**: todas as linhas da tabela esquerda + correspondências da direita (nulos onde não há correspondência)
- **Right Outer Join**: todas as linhas da tabela direita + correspondências da esquerda
- **Full Outer Join**: todas as linhas de ambas as tabelas (nulos onde não há correspondência)

**Configuração:**
1. Selecione as duas tabelas de input
2. Escolha o tipo de Join
3. Especifique as colunas de join de cada tabela (join keys)
4. Revise a resolução automática de conflitos de nomes de colunas

**Comportamentos e regras:**
- **Resolução automática de nomes duplicados**: Quick Sight renomeia automaticamente colunas com o mesmo nome (ex: `id` de ambas as tabelas vira `id` e `id_1`)
- **Colunas calculadas como join keys**: colunas criadas em steps anteriores podem ser usadas como chaves de join
- **Self-join**: não existe como tipo específico, mas pode ser implementado via **Divergência** (crie uma cópia do mesmo step e junte as duas ramificações)
- Join keys devem ter **tipos de dado compatíveis** — use o step Change Data Type se necessário
- Para mais de duas tabelas: encadeie steps de Join adicionais
- Adicione um step Rename após o Join para customizar os cabeçalhos auto-resolvidos

---

### 8. Aggregate
Sumariza dados agrupando colunas e aplicando funções de agregação. Equivale a SQL `GROUP BY`.

**Compatibilidade:** SPICE **apenas** (não disponível em Direct Query).

**Configuração:**
1. Selecione as colunas para **Group By** (dimensões)
2. Escolha as funções de agregação para as colunas de medida
3. Customize os nomes das colunas de output
4. Para `ListAgg` e `ListAgg distinct`: selecione a coluna a agregar e escolha o separador
5. Visualize os dados sumarizados no Preview Pane

**Funções de agregação por tipo de dado:**

| Tipo de Dado | Funções Suportadas |
|---|---|
| Numérico (integer, decimal) | `Average`, `Sum`, `Count`, `Count Distinct`, `Max`, `Min` |
| Date | `Count`, `Count Distinct`, `Max`, `Min`, `ListAgg`, `ListAgg distinct` (apenas date, não datetime) |
| String | `ListAgg`, `ListAgg distinct`, `Count`, `Count Distinct`, `Max`, `Min` |

**Detalhes do ListAgg:**
- `ListAgg`: concatena **todos** os valores do grupo com o separador definido
- `ListAgg distinct`: concatena apenas os valores **únicos** do grupo
- Separadores disponíveis: vírgula, traço, ponto-e-vírgula, pipe (`|`)
- Ordem padrão: crescente (ascending)
- Funciona com valores `date`, mas **não com `datetime`**

**Comportamentos especiais:**
- **Group By sem funções de agregação**: equivale a SQL `SELECT DISTINCT` — retorna combinações únicas
- Agregação reduz significativamente o número de linhas no dataset
- Diferentes funções de agregação podem ser aplicadas a colunas diferentes no mesmo step

---

### 9. Filter
Filtra linhas do dataset incluindo apenas as que atendem aos critérios especificados. Todas as condições dentro de um único step são combinadas com lógica **AND**.

**Configuração:**
1. Selecione a coluna a filtrar
2. Escolha o operador de comparação
3. Especifique os valores de filtro (com base no tipo de dado da coluna)
4. Adicione condições de filtro adicionais em outras colunas se necessário

**Operadores por tipo de dado:**

| Tipo de Dado | Operadores Suportados |
|---|---|
| Integer e Decimal | `Equals`, `Does not equal`, `Greater than`, `Less than`, `Is greater than or equal to`, `Is less than or equal to`, `Is between` |
| Date | `After`, `Before`, `Is between`, `Is after or equal to`, `Is before or equal to` |
| String | `Equals`, `Does not equal`, `Starts with`, `Ends with`, `Contains`, `Does not contain`, `Is in`, `Is not in` |

**Notas de uso:**
- **String "is in" / "is not in"**: insira múltiplos valores, um por linha
- **Numeric e date**: valores únicos (exceto `is between`, que requer dois valores)
- Múltiplas condições de filtro em um único step são **AND-das** entre si
- Para condições OR: use steps de Filter separados combinados com Append, ou remodele a lógica
- Resultados filtrados são visualizáveis em tempo real no Preview Pane

---

### 10. Pivot
Transforma valores de linhas em colunas únicas, convertendo dados de formato longo (long) para formato largo (wide). Útil para criar tabelas de comparação ou análises cross-tab.

**Compatibilidade:** SPICE **apenas** (não disponível em Direct Query).

**Configuração:**
1. **Pivot column**: selecione a coluna cujos valores se tornarão cabeçalhos de coluna (ex: `Category`)
2. **Pivot column row value**: filtre os valores específicos a incluir (ex: `Technology`, `Office Supplies`)
3. **Output column header**: customize os novos cabeçalhos (padrão: os valores da pivot column)
4. **Value column**: selecione a coluna a agregar (ex: `Sales`)
5. **Aggregation function**: escolha o método de agregação
6. **Group by**: especifique as colunas de agrupamento (ex: `Segment`)

**Exemplo:**
```
Entrada (long format):          Saída (wide format):
Segment  | Category   | Sales   Segment | Technology | Office Supplies
Consumer | Technology | 1000    Consumer| 1000       | 500
Consumer | Office Sup | 500     Corporate| 800       | 300
Corporate| Technology | 800
Corporate| Office Sup | 300
```

**Funções de agregação por tipo:**

| Tipo de Dado | Funções Suportadas |
|---|---|
| Integer e Decimal | `Average`, `Sum`, `Count`, `Count Distinct`, `Max`, `Min` |
| Date | `Count`, `Count Distinct`, `Max`, `Min`, `ListAgg`, `ListAgg distinct` (date apenas) |
| String | `ListAgg`, `ListAgg distinct`, `Count`, `Count Distinct`, `Max`, `Min` |

---

### 11. Unpivot
Transforma colunas em linhas, convertendo dados de formato largo (wide) para formato longo (long). Operação inversa do Pivot.

**Configuração:**
1. Selecione as colunas a despivotar em linhas
2. Defina os valores de linha do output (padrão: nome original da coluna); ex: `Technology`, `Office Supplies`, `Furniture`
3. Nomeie as duas novas colunas de output:
   - **Unpivoted column header**: nome para os ex-nomes de colunas (ex: `Category`)
   - **Unpivoted column values**: nome para os valores despivotados (ex: `Sales`)

**Exemplo:**
```
Entrada (wide format):              Saída (long format):
Segment  | Technology | Office Sup  Segment  | Category    | Sales
Consumer | 1000       | 500         Consumer | Technology  | 1000
                                    Consumer | Office Sup  | 500
```

**Comportamentos:**
- Todas as colunas não-despivotadas são **retidas** no output
- Cria automaticamente **duas novas colunas** (header + values)
- O número de linhas tipicamente **aumenta** após o unpivot
- Todas as colunas despivotadas devem ter **tipos de dado compatíveis**

---

## Funcionalidades Avançadas do Workflow

### Divergência (Divergence)
Cria múltiplos caminhos de transformação paralelos a partir de um único step.

**Compatibilidade:** SPICE **apenas** (não disponível em Direct Query).

**Como criar:**
1. Selecione o step onde deseja criar a divergência
2. Clique no ícone **+** que aparece
3. Configure o novo branch
4. Aplique transformações distintas a cada path
5. Use steps Join ou Append para recombinar os paths em um único output

**Limites:** até **5 paths divergentes** a partir de um único step.

**Casos de uso:**
- **Self-join**: aplique transformações diferentes às duas cópias da mesma tabela, depois junte-as
- **Transformações paralelas**: processe subconjuntos de colunas separadamente antes de recombinar
- **Datasets com lógicas de negócio diferentes**: crie versões diferentes do mesmo dado para diferentes análises num único workflow

**Boas práticas:**
- Nomeie os paths claramente para facilitar a visualização do workflow
- Planeje a estratégia de recombinação (Join ou Append) antes de divergir
- Use divergência para self-joins em vez de tentar referenciar a mesma tabela duas vezes

### Composite Datasets (Datasets Compostos)
Permite construir hierarquias de datasets usando datasets existentes como input de novos workflows.

**Compatibilidade:** SPICE e Direct Query (até **10 níveis** de aninhamento).

**Como criar:**
1. No step Input de um novo dataset, selecione **Add Data** → **Dataset**
2. Selecione um dataset existente como fonte
3. Aplique transformações adicionais
4. Salve como novo dataset

**Exemplo de hierarquia organizacional:**
| Papel | Ação | Output |
|---|---|---|
| Global Analyst | Cria dataset com lógica de negócio global | Dataset A |
| Americas Analyst | Usa Dataset A, adiciona lógica regional | Dataset B |
| US-West Analyst | Usa Dataset B, adiciona lógica local | Dataset C |

**Restrições críticas:**
- **Pai e filho devem estar na mesma experiência** (nova ou legada) — não é possível combinar entre as duas
- Se o dataset pai está na experiência legada, mude para a experiência legada para criar o filho
- Datasets de diferentes experiências aparecem **acinzentados (grayed out)** e não podem ser selecionados

**Boas práticas:**
- Estabeleça ownership claro para cada camada de transformação
- Documente as relações e dependências entre datasets
- Use nomes consistentes que reflitam a hierarquia (ex: `ds_global_sales`, `ds_br_sales`)
- Revise datasets upstream com cuidado — mudanças propagam para todos os filhos

---

## SPICE vs. Direct Query — O que está disponível em cada

| Step / Funcionalidade | SPICE | Direct Query |
|---|---|---|
| Input | ✅ | ✅ |
| Add Calculated Columns | ✅ | ✅ |
| Change Data Type | ✅ | ✅ |
| Rename Columns | ✅ | ✅ |
| Select Columns | ✅ | ✅ |
| Filter | ✅ | ✅ |
| Join | ✅ | ✅ |
| **Append** | ✅ | ❌ |
| **Aggregate** | ✅ | ❌ |
| **Pivot** | ✅ | ❌ |
| **Unpivot** | ✅ | ❌ |
| **Divergência** | ✅ | ❌ |
| Composite Datasets | ✅ | ✅ |

---

## Limites de Preparação de Dados

### Limites de tamanho do dataset (SPICE)
| Limite | Valor |
|---|---|
| Output máximo | 2 TB ou 2 bilhões de linhas |
| Tamanho total de input | Combinado não pode exceder 2 TB |
| Tamanho de tabelas secundárias | Combinado limitado a 20 GB |

> **Tabela primária** = a de maior tamanho no workflow; todas as demais são secundárias.

### Limites de estrutura do workflow
| Limite | Valor |
|---|---|
| Steps por workflow | Máximo 256 |
| Import steps (fontes) por workflow | Máximo 32 |
| Colunas em qualquer step intermediário | Até 2.048 |
| Colunas na tabela de output final | Até 2.000 |
| Paths divergentes a partir de um único step | Máximo 5 (SPICE apenas) |
| Níveis de dataset como fonte (composite) | Até 10 (SPICE e Direct Query) |

---

## Mudanças no Comportamento de Ingestão (Nova vs. Legada)

### Tratamento de inconsistências de tipo de dado durante ingestão no SPICE

| Comportamento | Experiência Legada | Nova Experiência |
|---|---|---|
| Célula com dado inválido (ex: texto numa coluna de data) | A **linha inteira** é ignorada (skipped) | Apenas a **célula problemática** é convertida para `NULL`; a linha é retida |
| Impacto no número de linhas | Dataset pode ter menos linhas que a fonte | Dataset tem mais linhas que o equivalente legado quando há inconsistências |
| Transparência de qualidade | Problemas silenciosos (linhas desaparecem) | Problemas explícitos (células nulas visíveis) |

**Implicação prática:** se você migrar um dataset da experiência legada para a nova, pode observar **mais linhas** no novo dataset. Isso é esperado e representa dados que antes eram descartados silenciosamente.

---

## Dataset Parameters (Apenas Experiência Legada)

Dataset parameters são parâmetros criados no nível do dataset — distintos dos parâmetros de análise (ver `parameters.md`).

**Disponível apenas na experiência legada.** Para usá-los, crie o dataset na experiência legada.

### Casos de uso
1. **Custom SQL em Direct Query**: insira dataset parameters no SQL customizado para criar filtros dinâmicos mais performáticos
2. **Variáveis reutilizáveis**: valores estáticos que aparecem em múltiplos locais do dataset podem ser modificados centralmente
3. **Migrar campos calculados para datasets**: copie campos calculados com parâmetros de uma análise para o nível do dataset, protegendo-os de modificações acidentais

### Limitações dos Dataset Parameters
- Não podem ser inseridos em Custom SQL de datasets armazenados no **SPICE** (somente Direct Query)
- Não suportam **cascading controls**
- **Select All** não é suportado em controles multivalorados mapeados a dataset parameters
- Somente até **128 dataset parameters** podem ser usados numa query customizada
- **Dynamic defaults** só podem ser configurados na página de análise, não no nível do dataset
- Emailed reports agendados usam os **valores padrão** dos parâmetros, não os valores selecionados pelos controles

---

## Dados Geoespaciais na Preparação (Apenas Experiência Legada)

Quick Sight reconhece os seguintes tipos geoespaciais:
- **Latitude** e **Longitude** (campos numéricos)
- **Country** (país)
- **State or Region** (estado ou região)
- **County or District** (condado ou distrito)
- **City** (cidade)
- **Zip or postal code** (CEP ou código postal)

**Nota:** suporte geoespacial **não está disponível em algumas regiões AWS** (incluindo China). Verifique a disponibilidade na sua região.

### Como rotular campos geoespaciais (experiência legada)
1. Na página de preparação de dados, selecione o campo na lista **Fields**
2. Clique no ícone de reticências (**…**) → escolha o tipo geoespacial correto
3. Ou clique no tipo de dado exibido sob o nome do campo na área de trabalho → escolha o tipo geoespacial desejado
4. Confirme: campos geoespaciais exibem um ícone de marcador de localização (📍)

### Criar hierarquias geoespaciais
Hierarquias permitem desambiguar entidades similares (ex: mesma cidade em dois estados).

1. No painel **Fields**, selecione um campo geoespacial
2. Clique em **…** → **Add to a hierarchy**
3. Escolha **Create a new geospatial hierarchy** ou **Add to existing geospatial hierarchy**
4. Nomeie a hierarquia

**Para hierarquia de lat/long:**
- Verifique que o campo de latitude está em **Field to use for latitude** e longitude em **Field to use for longitude**

**Para componentes geográficos:**
- **This hierarchy is for a single country**: selecione o país específico. Não é necessário ter todos os níveis da hierarquia
- **This hierarchy is for multiple countries**: selecione o campo que contém os nomes dos países

---

## Refresh de Dados SPICE

### Tipos de refresh
| Tipo | Disponibilidade | Observação |
|---|---|---|
| **Full refresh** | Standard e Enterprise | Reimporta todos os dados da fonte |
| **Incremental refresh** | Enterprise apenas | Fontes SQL-based; usa look-back window |

### Incremental Refresh — Detalhes
- Disponível apenas para fontes de dados **SQL-based** na Enterprise Edition
- Usa uma **look-back window** (janela de retrospecção) para filtrar apenas novos/modificados registros
- **Cuidado com Custom SQL complexo**: o banco pode não conseguir otimizar o filtro da look-back window, fazendo o incremental demorar **mais** que um full refresh
- Recomendação: refatore o Custom SQL se o incremental estiver lento

### Como fazer refresh
- **Manual**: página Datasets → menu do dataset → Refresh now
- **Durante edição**: botão de refresh na página de edição do dataset
- **Agendado**: Dataset → Schedule refresh → configure frequência (horária, diária, semanal, mensal) e timezone
- **Via API**: `CreateIngestion` com `IngestionType = FULL_REFRESH` ou `INCREMENTAL_REFRESH`

### Comportamentos especiais de refresh
- **Direct Query**: atualiza automaticamente ao abrir análise ou dashboard. Filter controls se atualizam a cada **24 horas**
- **Upload manual de arquivo**: Quick Sight **não armazena** os metadados de conexão do arquivo, portanto **não é possível fazer refresh automático** de arquivos carregados manualmente — mesmo se estiverem no SPICE
- **S3**: para refresh automático de dados do S3, crie o dataset usando o card de fonte de dados S3 (não via upload manual)
- **Credenciais**: Quick Sight precisa autenticar-se independentemente usando credenciais armazenadas para fazer refresh de SPICE

### Notificações de falha de refresh
Ao criar/editar um dataset SPICE, marque **Email owners when a refresh fails** para receber notificações quando a ingestão falhar. Não disponível para datasets criados via upload de arquivo.

---

## Fluxo Recomendado de Preparação de Dados (Nova Experiência)

```
1. PLANEJAMENTO
   - Mapeie as fontes de dados disponíveis
   - Defina o schema de output (colunas, tipos, nomes)
   - Identifique quais transformações são necessárias
   - Verifique se precisa de SPICE-only features (Append, Aggregate, Pivot, Unpivot, Divergência)

2. INPUT
   - Adicione um step Input para cada fonte
   - Para composite datasets: selecione datasets existentes como fonte

3. LIMPEZA
   - Change Data Type: corrija tipos incorretos
   - Rename Columns: padronize nomes de colunas
   - Filter: remova registros inválidos ou irrelevantes
   - Select Columns: remova colunas desnecessárias

4. TRANSFORMAÇÃO
   - Add Calculated Columns: crie métricas derivadas e campos auxiliares
   - Join: combine tabelas horizontalmente
   - Append: combine tabelas verticalmente (SPICE)
   - Aggregate: sumarize dados por dimensão (SPICE)
   - Pivot / Unpivot: remodeele o formato dos dados (SPICE)
   - Divergência: crie paths paralelos para transformações complexas (SPICE)

5. VALIDAÇÃO
   - Use o Preview Pane em cada step para validar os resultados
   - Verifique tipos de dado, valores nulos, contagem de linhas
   - Teste condições de borda (valores nulos, strings vazias, datas extremas)

6. PUBLICAÇÃO
   - Salve e publique o dataset
   - Configure schedule de refresh (se SPICE)
   - Ative notificações de falha de refresh
   - Documente o workflow (nomes descritivos para steps, dataset, colunas)
```

---

## Boas Práticas Gerais

1. **Nomeie steps descritivamente**: o nome padrão ("Filter", "Join") não diz o que o step faz; use "Filter_remove_cancelled_orders"
2. **Use a nova experiência para novos datasets**: não volte à legada sem necessidade — os novos recursos (Aggregate, Pivot, Divergência) são significativamente mais poderosos
3. **Mantenha hierarquias rasas**: composite datasets até 10 níveis são permitidos, mas hierarquias profundas aumentam complexidade de debugging
4. **SPICE para dados analíticos**: use SPICE para dashboards de leitura intensiva; Direct Query apenas quando os dados precisam ser em tempo real
5. **Teste ingestão antes de agendar refresh**: verifique se o dataset ingere corretamente antes de configurar schedules automáticos
6. **Atenção ao Append**: como é UNION ALL, duplicatas não são removidas — adicione um step Aggregate com Group By (sem funções) para deduplicar se necessário
7. **Self-joins via Divergência**: para self-joins, use Divergência + Join — não tente referenciar a mesma tabela duas vezes
8. **Tipos antes de Joins**: sempre verifique que as colunas de join key têm tipos compatíveis antes do step de Join
9. **Renomeie após Join**: colunas auto-resolvidas (ex: `id_1`) são confusas; sempre adicione um Rename logo após Join
10. **Documente composite datasets**: registre a cadeia de dependências para evitar que mudanças em um dataset pai quebrem análises downstream
