# API, CLI e SDKs do Amazon Quick Sight

Referência: https://docs.aws.amazon.com/quicksight/latest/APIReference/

---

## APIs Principais por Categoria

### Datasets
| Operação | Descrição |
|---|---|
| `CreateDataSet` | Cria um novo dataset |
| `UpdateDataSet` | Atualiza dataset existente |
| `DeleteDataSet` | Remove um dataset |
| `DescribeDataSet` | Retorna detalhes do dataset |
| `ListDataSets` | Lista datasets da conta |
| `CreateIngestion` | Inicia refresh manual do SPICE |
| `DescribeIngestion` | Status de uma ingestão SPICE |
| `ListIngestions` | Lista ingestões de um dataset |
| `UpdateDataSetPermissions` | Gerencia permissões de acesso |

### Data Sources
| Operação | Descrição |
|---|---|
| `CreateDataSource` | Cria uma nova fonte de dados |
| `UpdateDataSource` | Atualiza fonte de dados existente |
| `DeleteDataSource` | Remove uma fonte de dados |
| `DescribeDataSource` | Retorna detalhes da fonte |
| `ListDataSources` | Lista fontes de dados |
| `UpdateDataSourcePermissions` | Gerencia permissões |

### Analyses
| Operação | Descrição |
|---|---|
| `CreateAnalysis` | Cria uma análise |
| `UpdateAnalysis` | Atualiza análise |
| `DeleteAnalysis` | Remove análise (com período de recovery) |
| `DescribeAnalysis` | Detalhes da análise |
| `DescribeAnalysisDefinition` | Definição completa (JSON) da análise |
| `ListAnalyses` | Lista análises |
| `RestoreAnalysis` | Restaura análise deletada |
| `UpdateAnalysisPermissions` | Permissões |

### Dashboards
| Operação | Descrição |
|---|---|
| `CreateDashboard` | Cria dashboard (a partir de análise ou template) |
| `UpdateDashboard` | Atualiza dashboard |
| `DeleteDashboard` | Remove dashboard |
| `DescribeDashboard` | Detalhes do dashboard |
| `DescribeDashboardDefinition` | Definição JSON completa (útil para obter IDs de sheets e datasets) |
| `ListDashboards` | Lista dashboards |
| `ListDashboardVersions` | Lista versões publicadas |
| `UpdateDashboardPublishedVersion` | Atualiza versão publicada |
| `DescribeDashboardPermissions` | Permissões do dashboard |
| `UpdateDashboardPermissions` | Atualiza permissões |

### Templates
| Operação | Descrição |
|---|---|
| `CreateTemplate` | Cria template a partir de análise |
| `UpdateTemplate` | Atualiza template |
| `DeleteTemplate` | Remove template |
| `DescribeTemplate` | Detalhes do template |
| `ListTemplates` | Lista templates |
| `CreateTemplateAlias` | Cria alias (ex: PUBLISHED) para versão |
| `UpdateTemplatePermissions` | Compartilha template entre contas |

### Embedding
| Operação | Descrição |
|---|---|
| `GenerateEmbedUrlForRegisteredUser` | URL de embedding para usuário registrado |
| `GenerateEmbedUrlForAnonymousUser` | URL de embedding para usuário anônimo |

### Users & Groups
| Operação | Descrição |
|---|---|
| `RegisterUser` | Registra um novo usuário |
| `UpdateUser` | Atualiza informações do usuário |
| `DeleteUser` | Remove usuário |
| `DescribeUser` | Detalhes do usuário |
| `ListUsers` | Lista usuários do namespace |
| `CreateGroup` | Cria um grupo |
| `UpdateGroup` | Atualiza grupo |
| `DeleteGroup` | Remove grupo |
| `CreateGroupMembership` | Adiciona usuário ao grupo |
| `DeleteGroupMembership` | Remove usuário do grupo |
| `ListGroupMemberships` | Lista membros de um grupo |
| `ListUserGroups` | Lista grupos de um usuário |

### Namespaces
| Operação | Descrição |
|---|---|
| `CreateNamespace` | Cria namespace |
| `DeleteNamespace` | Remove namespace |
| `DescribeNamespace` | Detalhes do namespace |
| `ListNamespaces` | Lista namespaces |

### Folders (Pastas)
| Operação | Descrição |
|---|---|
| `CreateFolder` | Cria pasta |
| `UpdateFolder` | Atualiza pasta |
| `DeleteFolder` | Remove pasta |
| `DescribeFolder` | Detalhes da pasta |
| `ListFolders` | Lista pastas |
| `CreateFolderMembership` | Adiciona asset à pasta |
| `DeleteFolderMembership` | Remove asset da pasta |

---

## CLI — Exemplos Comuns

### Listar dashboards
```bash
aws quicksight list-dashboards \
  --aws-account-id 111122223333
```

### Criar ingestão SPICE (refresh manual)
```bash
aws quicksight create-ingestion \
  --aws-account-id 111122223333 \
  --data-set-id meu-dataset-id \
  --ingestion-id $(uuidgen)
```

### Verificar status de ingestão
```bash
aws quicksight describe-ingestion \
  --aws-account-id 111122223333 \
  --data-set-id meu-dataset-id \
  --ingestion-id ingestion-id-aqui
```

### Registrar usuário
```bash
aws quicksight register-user \
  --aws-account-id 111122223333 \
  --namespace default \
  --identity-type IAM \
  --iam-arn arn:aws:iam::111122223333:user/usuario \
  --user-role AUTHOR \
  --email usuario@empresa.com
```

### Gerar URL de embedding (dashboard para usuário registrado)
```bash
aws quicksight generate-embed-url-for-registered-user \
  --aws-account-id 111122223333 \
  --session-lifetime-in-minutes 600 \
  --user-arn arn:aws:quicksight:us-east-1:111122223333:user/default/meu-usuario \
  --allowed-domains '["https://meuapp.com"]' \
  --experience-configuration '{"Dashboard":{"InitialDashboardId":"dashboard-id"}}'
```

---

## SDKs

### Python (boto3)
```python
import boto3

client = boto3.client('quicksight', region_name='us-east-1')

# Listar datasets
response = client.list_data_sets(AwsAccountId='111122223333')
for dataset in response['DataSetSummaries']:
    print(dataset['DataSetId'], dataset['Name'])

# Criar ingestão SPICE
import uuid
response = client.create_ingestion(
    DataSetId='meu-dataset-id',
    IngestionId=str(uuid.uuid4()),
    AwsAccountId='111122223333'
)
print(response['IngestionStatus'])
```

### JavaScript (AWS SDK v3)
```javascript
import { QuickSightClient, ListDashboardsCommand } from "@aws-sdk/client-quicksight";

const client = new QuickSightClient({ region: "us-east-1" });
const response = await client.send(new ListDashboardsCommand({
  AwsAccountId: "111122223333",
}));
console.log(response.DashboardSummaryList);
```

---

## Quotas e Limites Importantes

| Recurso | Limite padrão |
|---|---|
| Datasets por análise | 50 |
| Sheets por dashboard | 20 |
| Visuais por sheet | 30 |
| Fontes de dados por conta | 200 |
| Datasets por conta | 200 (pode ser aumentado) |
| Capacidade SPICE | Varia por plano/conta |
| Session lifetime (embedding) | 15 min – 10 horas |
| Valores em lista de controle | 1.000 (com busca acima disso) |
| Campos RLS (SPICE) | 2.047 chars por campo |

Limites completos: https://docs.aws.amazon.com/quick/latest/userguide/data-source-limits.html
