# Datasets e Fontes de Dados no Amazon Quick Sight

---

## Fontes de dados suportadas

### AWS nativo
- Amazon Athena
- Amazon Aurora (MySQL e PostgreSQL)
- Amazon OpenSearch Service
- Amazon RDS (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server)
- Amazon Redshift (incluindo Redshift Serverless e Spectrum)
- Amazon S3 (CSV, TSV, CLF, ELF, JSON, Excel)
- AWS IoT Analytics
- Amazon SageMaker AI

### Bancos de dados em nuvem e on-premise
- MySQL, PostgreSQL, MariaDB, Oracle, Microsoft SQL Server
- Presto / Apache Spark
- Snowflake, Databricks, Teradata, SAP HANA
- MongoDB (via connector)
- IBM DB2

### SaaS e conectores
- Salesforce
- ServiceNow
- GitHub
- Jira
- Twitter
- Adobe Analytics
- Google Analytics

### Arquivo / upload direto
- CSV, TSV, Excel (.xlsx, .xls)
- JSON (arquivos simples)

---

## SPICE — Super-fast Parallel In-memory Calculation Engine

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/spice.html

### O que é SPICE
Motor de cálculo em memória do Quick Sight. Dados importados no SPICE são mais rápidos que consultas diretas, independentes de conexão com a fonte, e suportam mais usuários simultâneos.

### Quando usar SPICE
- Datasets grandes que seriam lentos com Direct Query
- Dashboards com muitos usuários simultâneos
- Cenários onde a fonte de dados não pode receber muitas queries (ex: banco transacional de produção)
- Dados que podem ser levemente defasados (dependendo do schedule de refresh)

### Quando usar Direct Query
- Dados que precisam ser em tempo real
- Datasets onde a latência de refresh do SPICE é inaceitável
- Dados com RLS herdado de dataset pai (datasets filho com SPICE não herdam RLS via Direct Query)

### Capacidade SPICE
- Cada conta AWS tem uma cota de capacidade SPICE (em GB) — verificável no console de administração
- Capacidade adicional pode ser comprada
- Cota padrão varia por região

### Cálculo de tamanho no SPICE
- Decimais e datas: 8 bytes/célula + 4 bytes auxiliar
- Strings: comprimento em UTF-8 + 24 bytes auxiliar (requer mais espaço por indexação)

### Quotas de SPICE para RLS
- Cada campo em datasets SPICE com RLS pode conter até **2.047 caracteres Unicode** (ou 65.534 com a nova experiência de preparação de dados)
- Em raros casos, pode atingir o limite de GB antes do limite de linhas

### Refresh de dados no SPICE
Caminho: Dataset → Edit → **Schedule refresh** (ou **Refresh now**)
- Schedules: horário, diário, semanal, mensal
- Refresh completo (full) ou incremental (para fontes suportadas)
- Programações de refresh são configuráveis por timezone

### Erros comuns de SPICE (INGESTION)
| Código | Causa | Solução |
|---|---|---|
| `INGESTION_CANCELED` | Cancelado pelo usuário | Re-run |
| `INGESTION_SUPERSEDED` | Nova ingestão iniciada durante ingestão em andamento | Evitar múltiplas edições em curto intervalo |
| `INTERNAL_SERVICE_ERROR` | Erro interno da AWS | Tentar novamente; abrir suporte se persistir |
| `INVALID_DATA_SOURCE_CONFIG` | Configurações de conexão inválidas | Verificar credenciais e endpoint |
| `INVALID_DATAPREP_SYNTAX` | Erro de sintaxe em campo calculado | Revisar fórmulas |
| `MISSING_SAGEMAKER_OUTPUT_FIELD` | Campo de saída SageMaker vazio | Verificar configuração do endpoint SageMaker |

---

## Criação e configuração de datasets

### Fluxo de criação
1. Quick Sight → **Datasets** → **New dataset**
2. Selecionar fonte de dados (nova ou existente)
3. Configurar conexão (credenciais, VPC se necessário)
4. Selecionar tabelas/query → configurar join (se múltiplas tabelas)
5. Modo de armazenamento: **Import to SPICE** ou **Direct query**
6. Preparação de dados (opcional): renomear campos, mudar tipos, criar campos calculados, adicionar filtros
7. Salvar

### Dataset a partir de dataset existente
Caminho: Datasets → **New dataset** → selecionar dataset existente

Permite criar hierarquias de datasets:
- Dataset pai → múltiplos datasets filho (cada time customiza para sua necessidade)
- Centraliza a gestão de métricas e mantém sincronização automática
- RLS/CLS só pode ser configurado em datasets filho
- Datasets filho com SPICE sincronizam com o dataset pai via schedule configurável

---

## Preparação de dados (Data Preparation)

### Operações disponíveis
- **Renomear** campos
- **Alterar tipo de dado** (string, int, decimal, date, geoespacial)
- **Excluir campos** desnecessários
- **Criar campos calculados** (materializado no SPICE se row-level)
- **Adicionar filtros** (filtros persistentes no dataset)
- **Join de tabelas** (inner, left, right, full outer)
- **Union de datasets** (empilhamento vertical)
- **Pivot/Unpivot**
- **Rename e reorder** de campos

### Joins
- Suporta: Inner, Left outer, Right outer, Full outer
- Múltiplos campos de join por relação
- Atenção: joins produzem produto cartesiano se mal configurados

### Tipos de dado geoespacial
- Latitude/Longitude: numérico
- Demais categorias geoespaciais (país, estado, cidade, CEP): string
- Geospatial data types usam metadata para interpretar o tipo físico

---

## Boas práticas

1. **Use tipos de dado corretos na preparação** — strings para IDs e CEPs, dates para datas
2. **Prefira SPICE** para dashboards de leitura intensiva
3. **Configure refresh schedules** adequados ao SLA de atualização dos dados
4. **Documente datasets** com screenshots, campos usados, cálculos, filtros — antes de editar
5. **Não remova colunas usadas em visuais** — isso quebrará análises existentes
6. **Use datasets filhos** para compartilhar métricas comuns entre times sem replicar lógica
7. **Monitore qual análise usa qual dataset**: Dataset → menu de gerenciamento → **Track usage**
