# BI Generativo e Amazon Q no Quick Sight

Fonte: https://docs.aws.amazon.com/pt_br/quick/latest/userguide/quicksight-gen-bi.html

---

## O que é o BI Generativo do Quick Sight

Recursos de IA generativa integrados ao Amazon Quick Sight (Amazon Q in Quick Sight), que permitem:
- Criar visualizações por linguagem natural
- Gerar resumos executivos de dados
- Fazer perguntas sobre dados em linguagem natural
- Gerar histórias de dados (data stories)
- Criar análises completas a partir de descrição textual

**Motor**: Amazon Bedrock (com detecção automática de abusos)

**Como acessar**: ícone de brilho (✨) no canto superior direito de qualquer página do Quick Sight

---

## Recursos de BI Generativo

### Q&A por linguagem natural
- Faça perguntas sobre os dados em inglês (e outros idiomas suportados)
- Quick Sight interpreta a pergunta, escolhe o visual adequado e exibe a resposta
- Ex: "Qual foi a receita por região no último trimestre?"

### Build analysis (criar análise por linguagem natural)
- Descreva o dashboard que deseja criar
- Quick Sight sugere visuais, dimensões e métricas automaticamente
- Possível refinar a sugestão por iteração

### Executive summaries (resumos executivos)
- Gera automaticamente um resumo textual dos dados exibidos em um dashboard
- Identifica tendências, outliers e pontos de destaque

### Data stories
- Cria narrativas baseadas em dados selecionados
- Combina texto e visuais em uma apresentação estruturada

### Topics (Tópicos Q)
- Vocabulário de negócios configurado pelo autor que mapeia termos do negócio para campos do dataset
- Permite que usuários usem termos próprios da empresa em vez de nomes técnicos de colunas
- Ex: "faturamento" → campo `net_revenue`

Caminho: Quick Sight → **Topics** → **New topic** → selecionar datasets → configurar vocabulário

---

## Configuração de BI Generativo

### Pré-requisitos
- Conta Quick Sight na Enterprise Edition (ou plan Pro/Business)
- Região com suporte ao Amazon Q in Quick Sight (verificar em `regions.html`)

### Habilitar Q em um dataset/análise
1. Crie ou edite um dataset
2. Configure um **Topic** associando campos do dataset a termos de negócio
3. Na análise, o ícone ✨ ficará disponível

### Configurar Topic
1. **Topics** → **New topic**
2. Selecione os datasets que o topic deve abranger
3. Configure:
   - **Friendly names**: nomes amigáveis para cada campo
   - **Synonyms**: sinônimos para campos
   - **Filters**: filtros padrão aplicados às perguntas
   - **Metrics**: métricas calculadas pré-definidas
   - **Date ranges**: períodos de tempo padrão

---

## Amazon Q Chat (Quick Apps)

Parte da plataforma Amazon Quick (além do Quick Sight), o Quick Chat permite:
- Conversa com agentes de IA sobre dados corporativos
- Criação de automações
- Integração com fontes de dados via conectores

Acesso: `quick.aws.com` → Chat ou via extensões para navegadores/Slack/Office

---

## Cross-region inference

Para recursos de BI Generativo:
- Quick Sight seleciona automaticamente a região ideal dentro da geografia do usuário para processar requests de inferência
- Requests dos EUA ficam nas regiões AWS dos EUA
- Objetivo: maximizar recursos computacionais disponíveis

---

## Limitações conhecidas

- Anomaly detection não suportada em datasets com RLS
- Alguns recursos de BI generativo disponíveis apenas em regiões específicas
- Topics requerem que os datasets estejam no SPICE (ou Direct Query configurado corretamente)
- Resposta Q limitada pelo vocabulário configurado no Topic

---

## Boas práticas

1. **Configure Topics cuidadosamente**: nomes amigáveis e sinônimos adequados melhoram muito a qualidade das respostas
2. **Filtre os campos do Topic**: inclua apenas campos relevantes para as perguntas esperadas
3. **Teste com perguntas reais**: use as perguntas que seus usuários fariam para validar a configuração do Topic
4. **Documente métricas no Topic**: defina métricas de negócio padrão (ex: "receita líquida" = sum(net_rev) - sum(discount))
5. **Habilite cross-region inference** para melhor disponibilidade e performance
