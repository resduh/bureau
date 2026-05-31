# Dashboards no Amazon Quick Sight

---

## Análises vs. Dashboards

| Aspecto | Análise | Dashboard |
|---|---|---|
| Quem pode editar | Autores (com permissão) | Ninguém (é um snapshot publicado) |
| Quem pode consumir | Autores | Readers e autores |
| Filtros interativos | Sim, pelo autor | Sim, pelo usuário via controles |
| Criação de filtros | Sim | Não (usa os controles definidos pelo autor) |
| Drill-down | Sim | Sim (se configurado pelo autor) |
| Embedding | Sim (análise) | Sim (dashboard — mais comum) |

---

## Publicar um Dashboard

Caminho: Análise → botão **Publish** (canto superior direito)

### Opções de publicação
1. **Publish new dashboard**: cria um novo dashboard com nome definido
2. **Replace existing dashboard**: atualiza um dashboard existente com o estado atual da análise

### Versioning
- Cada publicação cria uma nova versão do dashboard
- Usuários veem sempre a versão mais recente (ou uma versão fixada pelo admin)
- Possível reverter para versão anterior via console de administração

---

## Compartilhamento de Dashboards

Caminho: Dashboard → ícone de **Share** → **Share dashboard**

### Opções de compartilhamento
- **Usuários específicos** do Quick Sight
- **Grupos** do Quick Sight
- **Toda a conta** (todos os usuários do namespace)
- **Link público** (somente Quick Sight Standard — sem autenticação)

### Permissões de dashboard
| Permissão | Capacidades |
|---|---|
| Viewer (leitor) | Ver, filtrar com controles, exportar dados |
| Co-owner | Ver, publicar versão nova, compartilhar, gerenciar permissões |

---

## Estrutura de um Dashboard

### Sheets (abas)
- Cada dashboard pode ter até **20 sheets**
- Cada sheet pode ter até **30 visuais**
- Sheets podem ter nomes customizados e ícones
- Navegação entre sheets via abas no topo

### Controles
- Aparecem no topo de cada sheet
- Permitem ao usuário interagir com parâmetros e filtros sem editá-los
- Podem ser: dropdown, list, slider, date-picker, text field

### Filtros de sheet vs. cross-sheet
- Filtros de sheet: afetam apenas a sheet em que foram criados
- Cross-sheet: afetam múltiplas sheets ou toda a análise/dashboard

---

## Exportação de dados

Usuários de dashboard podem exportar:
- **Dados de um visual**: CSV dos dados subjacentes ao visual
- **Dashboard inteiro**: PDF ou Excel (se habilitado)

Habilitação de exportação: configurável por dashboard nas permissões de compartilhamento.

---

## Alertas e Agendamentos

### Alertas de dados (threshold alerts)
- Disponível em KPIs e métricas numéricas
- Notifica o usuário por e-mail quando o valor atinge/passa um limiar definido
- Caminho: visual KPI → ícone de sino → **Create alert**

### Agendamento de relatórios (email reports)
- Envia snapshot do dashboard por e-mail em schedule definido
- Formatos: PDF, CSV
- Caminho: Dashboard → **Share** → **Schedule email reports**
- Requer que os destinatários tenham acesso ao dashboard

---

## Dashboards e Templates (via API)

### Criar template de dashboard
A API do Quick Sight permite criar **templates** a partir de análises. Templates são úteis para replicar dashboards entre contas AWS ou para provisionar dashboards para novos clientes (multi-tenant SaaS).

Fluxo:
1. `CreateTemplate` a partir de uma análise existente
2. `CreateDashboard` a partir do template em outra conta (após compartilhar o template)
3. `UpdateDashboard` para atualizar a partir de nova versão do template

### APIs relevantes
- `CreateDashboard` / `UpdateDashboard` / `DeleteDashboard`
- `DescribeDashboard` / `DescribeDashboardDefinition`
- `ListDashboardVersions`
- `CreateTemplate` / `UpdateTemplate` / `DescribeTemplate`
- `DescribeDashboardPermissions` / `UpdateDashboardPermissions`

---

## Boas práticas

1. **Separe análises de dashboards**: use análise para exploração, dashboard para comunicação
2. **Documente sheets e controles**: nomeie sheets de forma descritiva
3. **Versionamento**: mantenha ao menos uma versão anterior como backup antes de publicar mudanças grandes
4. **Controles no topo**: posicione controles de filtro de forma intuitiva — os mais usados primeiro
5. **Cross-sheet para filtros globais**: use filtros cross-sheet para garantir consistência entre sheets
6. **Email reports**: configure agendamentos para stakeholders que não acessam o dashboard regularmente
