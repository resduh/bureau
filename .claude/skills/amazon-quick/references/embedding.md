# Embedding Analytics no Amazon Quick Sight

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/embedded-analytics-api.html

---

## Visão Geral

Quick Sight permite embeddar dashboards, visuais individuais, a barra Q (busca por linguagem natural) e a experiência Quick Sight completa em aplicações web externas.

### Dois perfis de usuário para embedding

| Perfil | Descrição | API |
|---|---|---|
| **Registered user** | Usuário provisionado no Quick Sight | `GenerateEmbedUrlForRegisteredUser` |
| **Anonymous user** | Usuário não provisionado; autenticado pela aplicação | `GenerateEmbedUrlForAnonymousUser` |

---

## Fluxo de embedding (visão geral)

```
1. Aplicação server-side autentica o usuário
2. Server assume IAM role com permissões Quick Sight
3. Server chama GenerateEmbedUrl* API → recebe URL com token de autenticação
4. Server retorna a URL para o frontend
5. Frontend usa o Embedding SDK (JS) para renderizar o dashboard
```

**⚠️ A geração de URL deve ocorrer no server-side** — nunca exponha credenciais AWS ou URLs geradas diretamente no cliente.

---

## Pré-requisitos

### IAM
Caminho: Configurar IAM role com permissões adequadas

**Para usuários registrados:**
```json
{
  "Effect": "Allow",
  "Action": "quicksight:GenerateEmbedUrlForRegisteredUser",
  "Resource": "*"
}
```

**Para usuários anônimos:**
```json
{
  "Effect": "Allow",
  "Action": "quicksight:GenerateEmbedUrlForAnonymousUser",
  "Resource": "*"
}
```

Para novos usuários autenticados just-in-time, adicione também `quicksight:RegisterUser`.

### Compartilhar assets
- Para usuários registrados: compartilhe o dashboard/análise com o usuário antes do embedding
- Alternativa: adicione todos os assets a uma pasta e compartilhe a pasta
- APIs relevantes: `DescribeDashboardPermissions`, `UpdateDashboardPermissions`

---

## Geração de URL de Embedding

### CLI — Dashboard para usuário registrado
```bash
aws quicksight generate-embed-url-for-registered-user \
  --aws-account-id 111122223333 \
  --session-lifetime-in-minutes 600 \
  --user-arn arn:aws:quicksight:us-east-1:111122223333:user/default/embedding_role/session \
  --allowed-domains '["https://myapp.com","https://app.mycompany.com"]' \
  --experience-configuration Dashboard={InitialDashboardId=dashboard-id-aqui}
```

### Parâmetros comuns
| Parâmetro | Descrição |
|---|---|
| `--session-lifetime-in-minutes` | Duração da sessão embedded (15 min–10 h) |
| `--allowed-domains` | Lista de domínios autorizados a usar o URL |
| `--experience-configuration` | Tipo de experiência: Dashboard, Visual, QSearchBar, etc. |

---

## Embedding SDK (JavaScript)

NPM: `amazon-quicksight-embedding-sdk`

CDN: `https://unpkg.com/amazon-quicksight-embedding-sdk@2.11.3/dist/quicksight-embedding-js-sdk.min.js`

### Exemplo básico — Dashboard

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://unpkg.com/amazon-quicksight-embedding-sdk@2.11.3/dist/quicksight-embedding-js-sdk.min.js"></script>
</head>
<body>
  <div id="experience-container"></div>
  <script type="text/javascript">
    const embedDashboard = async () => {
      const { createEmbeddingContext } = QuickSightEmbedding;

      const embeddingContext = await createEmbeddingContext({
        onChange: (changeEvent, metadata) => {
          console.log('Context changed:', changeEvent, metadata);
        },
      });

      const frameOptions = {
        url: "<URL_GERADA_PELO_SERVER>",
        container: '#experience-container',
        height: "700px",
        width: "1000px",
        resizeHeightOnSizeChangedEvent: true,    // auto-fit ao container
      };

      const contentOptions = {
        parameters: [
          { Name: "Region", Values: ["BR"] },   // parâmetros iniciais
        ],
        onMessage: async (messageEvent) => {
          switch (messageEvent.eventName) {
            case 'CONTENT_LOADED':
              console.log('Dashboard carregado!');
              break;
            case 'ERROR_OCCURRED':
              console.error('Erro:', messageEvent.message.errorCode);
              break;
          }
        },
      };

      const embeddedDashboard = await embeddingContext.embedDashboard(frameOptions, contentOptions);
    };

    embedDashboard();
  </script>
</body>
</html>
```

### Opções do frameOptions
| Opção | Descrição |
|---|---|
| `url` | URL gerada pela API de embedding |
| `container` | Seletor CSS ou elemento DOM |
| `height` / `width` | Dimensões do frame |
| `resizeHeightOnSizeChangedEvent` | Auto-fit ao container (padrão: true) |
| `footerPaddingEnabled` | Adiciona 22px extra no fundo para o rodapé "Powered by QuickSight" |

### Passagem de parâmetros iniciais via SDK
```javascript
parameters: [
  { Name: "NomeParam", Values: ["valor1"] },
  { Name: "MultiValorParam", Values: ["A", "B", "C"] },  // multivalorado
]
```

### Alterar parâmetros programaticamente (após carregamento)
```javascript
await embeddedDashboard.setParameters([
  { Name: "Region", Values: ["US"] },
]);
```

### Eventos suportados
| Evento | Quando dispara |
|---|---|
| `CONTENT_LOADED` | Visuais totalmente carregados |
| `ERROR_OCCURRED` | Erro ao renderizar (ver `errorCode`) |
| `PARAMETERS_CHANGED` | Usuário alterou parâmetros |
| `SELECTED_SHEET_CHANGED` | Usuário trocou de sheet |
| `SIZE_CHANGED` | Dimensão do conteúdo mudou |

### Códigos de erro comuns
| Código | Causa |
|---|---|
| `Forbidden` | Token de autenticação da URL expirou |
| `Unauthorized` | Sessão inválida |

---

## Runtime Filtering (Embedding)

Fonte: https://docs.aws.amazon.com/quick/latest/userguide/embedding-runtime-filtering.html

Permite aplicar filtros programaticamente em dashboards embedded via SDK.

### Terminologia
- **FilterGroup**: grupo de filtros (internamente OR-ed)
- **Filter**: filtro individual (category, numeric, datetime)
- FilterGroups diferentes são AND-ed entre si

### Pré-requisitos
- **Sheet ID**: obtido via `embeddedDashboard.getSheets()`
- **Dataset column identifier**: obtido via `DescribeDashboardDefinition` API

### Aplicar filtro via SDK
```javascript
await embeddedDashboard.addFilterGroups([
  {
    FilterGroupId: "filter-group-1",
    Filters: [{
      CategoryFilter: {
        FilterId: "filter-1",
        Column: { DataSetIdentifier: "dataset-id", ColumnName: "Region" },
        Configuration: {
          FilterListConfiguration: {
            MatchOperator: "CONTAINS",
            CategoryValues: ["BR", "US"],
          }
        }
      }
    }],
    ScopeConfiguration: { SelectedSheets: { SheetVisualScopingConfigurations: [
      { SheetId: "sheet-id", Scope: "ALL_VISUALS" }
    ]}},
    CrossDataset: "ALL_DATASETS",
    Status: "ENABLED",
  }
]);
```

---

## Quick Chat Embedding (Q / Gen AI)

Para embeddar a experiência de chat com IA do Amazon Q in Quick Sight:

```javascript
const embeddedQuickChat = await embeddingContext.embedQSearchBar(frameOptions, {
  iconClosedCallback: () => {},
  iconOpenedCallback: () => {},
  onMessage: async (messageEvent) => { ... },
});
```

---

## Auditoria

- Use **AWS CloudTrail** para obter logs de:
  - Número de dashboards embedded
  - Usuários da experiência embedded
  - Taxas de acesso

---

## Boas práticas de Embedding

1. **Sempre gere URLs no server-side** — nunca exponha credenciais AWS no frontend
2. **Configure `allowed-domains` restritivamente** — liste apenas os domínios necessários
3. **Defina session lifetime adequado** — balanceie segurança vs. UX (re-autenticação)
4. **Passe parâmetros iniciais via SDK** para personalizar a view por usuário
5. **Para multitenant**: combine parâmetros iniciais + RLS com tags de sessão (usuários anônimos)
6. **Use `CONTENT_LOADED` event** para mostrar loading state na aplicação host
