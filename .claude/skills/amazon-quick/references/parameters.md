# Parâmetros no Amazon Quick Sight

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/parameters-in-quicksight.html

---

## O que são parâmetros?

*Parâmetros* são variáveis nomeadas que transferem um valor para uso em ações ou objetos. Permitem que usuários de dashboard interajam com recursos de forma menos técnica. Também conectam um dashboard a outro (drill-through entre análises).

**Onde parâmetros podem ser referenciados:**
- Campos calculados (exceto parâmetros multivalorados)
- Filtros
- URLs de dashboard e análise
- Ações (custom actions)
- Títulos e descrições de análise

**Casos de uso comuns:**
- Usar um cálculo para transformar dados exibidos na análise
- Controles interativos que permitem filtrar sem criar filtros próprios
- Drill-through de um dashboard para outro (passando valores via URL)
- Análises what-if

---

## Criar ou Editar um Parâmetro Básico

Caminho: Análise → ícone **Parâmetros** (no topo da página) → **+ Adicionar**

### Campos da tela de criação

| Campo | Descrição |
|---|---|
| **Nome** | Identificador alfanumérico do parâmetro (usado em URLs como `p.NomeParam`) |
| **Tipo de dados** | String, Número, Inteiro ou Datetime |
| **Valores** | Valor único ou Múltiplos valores (não aplicável a Datetime; multivalorado não suporta padrões dinâmicos) |
| **Valor padrão estático** | Usado no carregamento inicial se não houver padrão dinâmico ou parâmetro de URL |

### Tipos de dados e configurações específicas

**String / Número / Inteiro:**
- Escolha "Valor único" ou "Múltiplos valores"
- Defina valores padrão estáticos (um ou mais)
- "Mostrar como em branco por padrão" — apenas para multivalorado
- Parâmetros multivalorados não suportam padrões dinâmicos

**Datetime:**
- Granularidade: Dia, Hora, Minuto ou Segundo
- Data padrão: Data fixa (seletor) ou Data relativa (Hoje, Ontem, ou condição de filtro com intervalo e período)

### Valor padrão dinâmico
- Valor padrão por usuário para o primeiro carregamento
- Não impede o usuário de selecionar outro valor
- Disponível apenas em parâmetros de valor único
- Campos calculados **não** podem ser usados como padrões dinâmicos

### Valor reservado (para "Selecionar tudo")
O valor reservado é atribuído ao parâmetro quando o usuário escolhe **Selecionar tudo**. Configurável em **Configurações avançadas**:
- **Valor recomendado** (padrão): `"ALL_VALUES"` (String), `Long.MIN_VALUE` = -9.223.372.036.854.775.808 (Número), `Int.MIN_VALUE` = -2147483648 (Inteiro)
- **Nulo**
- **Valor personalizado**

> O valor reservado não pode ser usado em consumidores de parâmetros (filtros, controles, campos calculados, ações customizadas) e não aparece na lista de controles.

---

## Controles de Parâmetro

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/parameters-controls.html

### Como adicionar um controle

Caminho: Parâmetro → menu `v` → **Add control**

### Estilos de controle disponíveis

| Estilo | Tipo de dado | Observação |
|---|---|---|
| **Text field** | String, Número | Entrada de texto livre (valor único) |
| **Text field - multiline** | String, Número | Múltiplos valores; separador: quebra de linha, vírgula, pipe `\|`, ponto-e-vírgula |
| **Dropdown** | String, Número | Lista suspensa, seleção única |
| **Dropdown multiselect** | String, Número | Lista suspensa, múltipla seleção |
| **List** | String, Número | Lista visível, seleção única |
| **List - multiselect** | String, Número | Lista visível, múltipla seleção |
| **Slider** | Número | Deslizante numérico |
| **Date-picker** | Datetime | Calendário; suporta customização de formato de data |

### Limitações dos controles
- Listas exibem até **1.000 valores**; acima disso, uma caixa de busca aparece automaticamente
- Busca com wildcard é suportada
- Multiselect list é compatível com URLs de análise/dashboard, ações customizadas e filtros customizados (somente igual ou diferente)
- O campo ligado ao dataset deve ser um campo real (calculated fields não são suportados)

### Configuração de dropdown com valores

**Specific values**: lista de valores fixos (um por linha, sem espaços ou vírgulas separadores)

**Link to a dataset field**: vincula a um campo de dataset; os valores são dinamicamente carregados (unionados com os padrões estáticos do parâmetro).

### Controle cascading (valores relevantes)
Ative **Show relevant values only** para criar um controle cascading: filtra as opções do controle filho com base no que foi selecionado no controle pai.

Restrições do cascading:
- Controles cascading devem estar vinculados a colunas do **mesmo dataset**
- O controle filho deve ser do tipo dropdown ou list
- O controle pai pode ser: parâmetro String/Inteiro/Numérico, filtro de string (exceto Top-Bottom), filtro numérico não-agregado, filtro de data (exceto Top-Bottom)

### Opções do menu de controle (ícone `v`)
- **Reset**: restaura ao estado padrão
- **Refresh list**: atualiza os valores do dropdown (para dropdowns vinculados a campo de dataset)
- **Edit**: reabre a tela de edição
- **Delete**: remove o controle (pode ser recriado pelo menu do parâmetro)

### Ordenação customizada de controles
Caminho: Controle → ícone de lápis → painel **Format control** → seção **Sort**

**Controles com valores específicos:**
- Ascending (A–Z, 0–9)
- Descending (Z–A, 9–0)
- User-defined order (padrão — exibe na ordem em que foram inseridos)

**Controles vinculados a campo de dataset:**
- Sort by control column: ordena pelo campo vinculado; escolha direção e função de agregação
- Sort by another field: ordena por outro campo do mesmo dataset (ex: ordenar regiões por receita total)

Funções de agregação disponíveis para campos numéricos: No aggregation, Sum, Average, Count, Distinct count, Min, Max, Median, Percentile, Var, Stdev. Para campos não-numéricos: No aggregation, Count, Distinct count.

---

## Conectar parâmetros a consumidores

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/parameters-connections.html

Após criar o parâmetro, conecte-o a pelo menos um consumidor para que ele funcione.

### Criar filtro usando parâmetro
Caminho: ícone **Filter** → criar **Custom Filter** → ativar **Use parameters** → selecionar o parâmetro elegível.

### Criar controle
Caminho: ícone **Parameters** → selecionar parâmetro → **Add control**.

### Usar parâmetro em campo calculado
Caminho: **Add** (canto superior esquerdo) → editar ou criar campo calculado. A lista de parâmetros aparece abaixo da lista de campos.

> Parâmetros multivalorados **não** podem ser usados em campos calculados.

### Criar URL action
Caminho: menu `v` em um visual → **URL Actions**.

---

## Parâmetros em URLs

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/parameters-in-a-url.html

### Sintaxe básica
```
https://<region>.quicksight.aws.amazon.com/sn/dashboards/<dashboardId>#p.<NomeParam>=<valor>
```

Os valores após `#` são *fragments* — não são recebidos nem logados pelos servidores AWS (mais seguro).

### Regras de sintaxe

| Regra | Exemplo |
|---|---|
| Parâmetros prefixados com `p.` | `#p.region=WA` |
| Valor via `=` (sem aspas para literais) | `p.teamMember=12` |
| Múltiplos parâmetros separados por `&` | `p.state=WA&p.year=2024` |
| Retornar todos os valores | `p.region="[ALL]"` |
| Valor nulo | `p.population=%00` |
| Parâmetro multivalorado (URL direta): repetir o parâmetro | `p.city=NY&p.city=Seattle` |
| Em custom actions: nome do parâmetro alvo começa com `$` | `<<$passThroughParam>>` |
| Em custom actions: valor de parâmetro com ângulos | `<<dashboardParam1>>` |

### Exemplo completo com múltiplos parâmetros
```
https://us-east-2.quicksight.aws.amazon.com/sn/dashboards/abc123#p.shipdate=2018-09-30 08:01&p.city=New York&p.city=Seattle&p.teamMember=12&p.percentageRank=2.3
```

O navegador encoda automaticamente espaços e caracteres especiais.

### Formatos de data válidos para parâmetros
- `2017-05-29T00%3A00%3A00`
- `2018-04-04 14:51 -08:00`
- `Wed Apr 04 2018 22:51 GMT+0000`

O servidor converte para UTC e envia como string sem fuso horário.

---

## Parâmetros em títulos e descrições

Referencie parâmetros em títulos e descrições de visuais usando a sintaxe `${NomeParam}`. O valor atual do parâmetro será exibido dinamicamente no título/descrição.

---

## Boas práticas

1. **Nomeie parâmetros de forma descritiva** — o nome aparece na URL e nos títulos
2. **Sempre crie um consumidor** — parâmetro sem consumidor não tem efeito
3. **Para filtros interativos simples**: crie parâmetro → controle dropdown → filtro customizado usando o parâmetro
4. **Para drill-through entre dashboards**: use URL action + parâmetros no fragmento da URL
5. **Para análises what-if**: use parâmetro numérico + campo calculado que referencia o parâmetro
6. **Cascading controls**: vincule sempre a campos do mesmo dataset para evitar erros
