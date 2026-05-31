# Administração do Amazon Quick Sight

---

## Tipos de conta

### Quick Sight standalone (quick.aws.com)
- Acesso sem necessidade de conta AWS
- Planos: Free, Free Trial Plus, Paid Plus
- Autenticação: e-mail ou login social

### Quick Sight via AWS Console
- Integrado à conta AWS
- IAM Identity Center ou IAM para autenticação
- Faturamento padrão AWS: assinaturas por usuário + capacidade SPICE

---

## Personas de usuário e assinaturas

| Persona | Capacidades | Tier |
|---|---|---|
| **Reader (Leitor)** | Consumir dashboards, filtrar com controles, exportar | Standard / Pro |
| **Author (Autor)** | Criar datasets, análises, dashboards; publicar | Standard / Pro |
| **Admin (Administrador)** | Tudo de Author + gerenciar usuários, grupos, custos | Standard / Pro |

Assinaturas Pro fornecem acesso a ferramentas avançadas (BI generativo, embedding, etc).

---

## Gerenciamento de usuários

Caminho (AWS Console): Quick Sight → ícone de pessoa → **Manage Quick Sight** → **Manage users**

### Convidar usuários
- Via e-mail (para usuários IAM ou IAM Identity Center)
- Via API: `RegisterUser`
- Provisionamento just-in-time via SAML/SSO

### Tipos de identidade suportados
- **Quick Sight identity**: usuários gerenciados diretamente pelo Quick Sight
- **IAM**: usuários IAM com políticas de acesso
- **IAM Identity Center**: SSO com IdP corporativo (Okta, Azure AD, etc.)

### Remover usuários
- Remove o acesso ao Quick Sight
- Assets criados pelo usuário **não são deletados automaticamente**
- Transfira ownership antes de remover

---

## Gerenciamento de grupos

Caminho: **Manage Quick Sight** → **Manage groups**

- Grupos facilitam o compartilhamento de recursos com múltiplos usuários
- Grupos podem ser sincronizados do IdP via IAM Identity Center
- Datasets, análises e dashboards podem ser compartilhados com grupos

---

## Namespaces

- Permitem separar usuários e grupos dentro da mesma conta AWS
- Útil para SaaS multi-tenant: cada cliente em um namespace separado
- Namespace padrão: `default`
- Criação via API: `CreateNamespace`

---

## Monitoramento de custos e uso

Caminho: **Manage Quick Sight** → **Your subscriptions** / **SPICE capacity**

### Verificar capacidade SPICE
- Capacidade total e utilizada por conta
- Comprar capacidade adicional via console ou API

### Relatórios de uso
- CloudWatch: métricas de uso de recursos
- CloudTrail: audit log de ações de API
- Quick Sight Usage Reports: relatórios de utilização de usuários e assets

---

## Configurações de conta

Caminho: **Manage Quick Sight** → **Account settings**

- Notificação de e-mail do administrador
- Terminação da assinatura
- Configurações de capacidade SPICE
- Versão da edição (Standard vs. Enterprise)
- IAM role padrão para Quick Sight

---

## Permissões para AWS resources

Caminho: **Manage Quick Sight** → **Security & permissions**

Permite que Quick Sight acesse:
- Amazon S3 (para datasources e manifests)
- Amazon Athena
- Amazon RDS / Redshift (via IAM role)
- AWS Secrets Manager (para credenciais de fontes de dados)
- Amazon SageMaker AI

**IAM Role do Quick Sight**: `aws-quicksight-service-role-v0` (criada automaticamente)

---

## VPC Connections

Para conectar o Quick Sight a fontes de dados dentro de VPC privada:

Caminho: **Manage Quick Sight** → **Manage VPC connections** → **Add VPC connection**

Pré-requisitos:
- Subnet IDs na VPC onde a fonte de dados está
- Security group que permite tráfego do Quick Sight para a fonte
- Elastic Network Interface (ENI) criada pelo Quick Sight na VPC

---

## Chaves de criptografia (KMS)

Por padrão, dados do Quick Sight são criptografados com chave gerenciada pela AWS.

Para Customer Managed Key (CMK):
Caminho: **Manage Quick Sight** → **Account settings** → **Key management**

Configurar CMK requer permissões KMS adequadas na IAM role do Quick Sight.

---

## Auditoria (CloudTrail)

Ações do Quick Sight são logadas no AWS CloudTrail:
- Criação/atualização/deleção de recursos
- Compartilhamento de assets
- Acesso a dashboards embedded
- Mudanças de permissão

Caminho AWS Console: CloudTrail → **Event history** → filtrar por `EventSource: quicksight.amazonaws.com`

---

## Boas práticas de administração

1. **Use grupos em vez de permissões individuais** — facilita gerenciamento em escala
2. **Configure IAM Identity Center** para SSO corporativo em vez de usuários locais
3. **Monitore SPICE capacity** regularmente para evitar falhas de refresh
4. **Use namespaces** para isolamento em cenários multi-tenant
5. **Revise permissões regularmente** — remova acessos de usuários inativos
6. **Configure CMK** para dados sensíveis que requerem controle de chave
7. **Habilite CloudTrail** para auditoria de segurança e compliance
