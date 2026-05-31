# Segurança no Amazon Quick Sight — RLS, CLS e IAM

---

## Row-Level Security (RLS) — Segurança por Linha

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/row-level-security.html

### O que é RLS
Restringe quais **linhas de dados** cada usuário pode ver em um dataset. Disponível na **Enterprise Edition**.

Quando o dataset compartilhado tem RLS:
- **Dataset owners**: veem todos os dados
- **Readers**: veem apenas as linhas permitidas pelas regras de permissão

### Tipos de RLS

#### 1. User-based rules (regras por usuário/grupo)
Fonte: https://docs.aws.amazon.com/quick/latest/userguide/restrict-access-to-a-data-set-using-row-level-security.html

Crie um arquivo ou query com as regras de permissão:
- Colunas: `UserName` ou `GroupName` (ou `UserARN` / `GroupARN`)
- Uma coluna para cada campo a ser filtrado
- Valor `NULL` = acesso a todos os valores daquele campo
- Se um usuário/grupo **não tem regra** → sem acesso a nenhum dado

**Exemplo de tabela de regras:**
```
UserName       | Region  | Product
alice@corp.com | BR      | NULL     → Alice vê BR, todos os produtos
bob@corp.com   | US      | Widget   → Bob vê US + apenas Widget
carol@corp.com | NULL    | NULL     → Carol vê tudo
```

**Limitações:**
- RLS funciona apenas para campos com dados textuais (string, char, varchar)
- **Não funciona** para campos de data ou numéricos
- Anomaly detection não é suportada em datasets com RLS
- Datasets filho SPICE herdando RLS de pai: apenas via Direct Query

#### 2. Tag-based rules (regras por tags de sessão)
Fonte: https://docs.aws.amazon.com/quick/latest/userguide/quicksight-dev-rls-tags.html

Usado **exclusivamente** para embedded dashboards com usuários anônimos (não provisionados no Quick Sight).

- Tags são strings definidas pelo usuário que identificam a sessão
- Configuradas via `GenerateEmbedUrlForAnonymousUser` API com `SessionTags`
- Tags são mapeadas para colunas do dataset
- **Importante:** trate as session tags como credenciais de segurança — nunca exponha ao client-side

**IAM/Quick identity não suporta RLS tags.**

### Como aplicar RLS a um dataset
1. Crie o arquivo/query de regras
2. Dataset → Edit → **Row-level security**
3. Adicione o dataset de permissões
4. Selecione o campo de identificação (UserName ou GroupName)
5. Salve e publique

---

## Column-Level Security (CLS) — Segurança por Coluna

Restringe quais **colunas** cada usuário pode ver em um dataset.

### Como configurar
Caminho: Dataset → Edit → **Column-level security**

- Define quais usuários/grupos podem ver quais campos
- Pode ser configurado apenas em **datasets filho** (não em datasets raiz)
- Combinável com RLS para controle granular (linha + coluna)

---

## IAM — Gerenciamento de Acesso

### Permissões IAM relevantes

| Operação | Permissão IAM |
|---|---|
| Registrar usuário | `quicksight:RegisterUser` |
| Listar usuários | `quicksight:ListUsers` |
| Gerar URL embedded (usuário registrado) | `quicksight:GenerateEmbedUrlForRegisteredUser` |
| Gerar URL embedded (anônimo) | `quicksight:GenerateEmbedUrlForAnonymousUser` |
| Assumir role para embedding | `sts:AssumeRole` |
| Criar dataset | `quicksight:CreateDataSet` |
| Atualizar dataset | `quicksight:UpdateDataSet` |
| Descrever permissões de dashboard | `quicksight:DescribeDashboardPermissions` |
| Atualizar permissões de dashboard | `quicksight:UpdateDashboardPermissions` |

### IAM Identity Center (SSO)
Quick Sight suporta integração com IAM Identity Center para SSO:
- Usuários autenticam via seu provedor de identidade corporativo
- Quick Sight respeita as permissões configuradas

### Autenticação para embedding
Para embedding com usuários registrados:
1. Criar IAM role com permissão `quicksight:GenerateEmbedUrlForRegisteredUser`
2. Aplicação server-side assume a role via `sts:AssumeRole`
3. Usa as credenciais temporárias para chamar a API de geração de URL
4. Retorna a URL gerada ao frontend

---

## Compartilhamento de Recursos

### Compartilhamento de análises
- Análises podem ser compartilhadas com usuários ou grupos específicos
- Permissões: VIEW (somente leitura) ou OWNER (pode editar e compartilhar)

### Compartilhamento de dashboards
- Dashboards podem ser compartilhados com usuários, grupos ou toda a conta
- Permissões de dashboard são separadas das permissões de análise

### Compartilhamento de datasets
- Datasets são compartilhados independentemente de análises
- Usuários com acesso ao dataset podem criar suas próprias análises

### Folders (Pastas)
- Organizam recursos do Quick Sight
- Compartilhamento de pastas propaga permissões para os recursos dentro

---

## Criptografia

- **Em repouso**: dados criptografados com AWS KMS (padrão) ou chave gerenciada pelo cliente
- **Em trânsito**: TLS em todas as conexões
- **VPC connections**: possível conectar fontes de dados dentro de VPC privada via VPC endpoint ou conexão VPC do Quick Sight

---

## Boas práticas de segurança

1. **RLS para dados multitenant**: sempre use RLS quando diferentes usuários devem ver subconjuntos diferentes dos mesmos dados
2. **Tags de sessão**: trate como credenciais — nunca exponha ao frontend
3. **Princípio de menor privilégio**: compartilhe apenas os datasets necessários com cada usuário/grupo
4. **Audoria**: use AWS CloudTrail para monitorar ações no Quick Sight
5. **VPC**: use conexões VPC para fontes de dados em redes privadas
6. **Chave KMS própria**: para dados sensíveis, use Customer Managed Key (CMK)
