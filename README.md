![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Clustering-F7931E?logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?logo=plotly&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

# Marketing Funnel Olist — Growth, CRM & Segmentação de Vendedores

Análise do funil de aquisição de vendedores da Olist — do primeiro contato
(Marketing Qualified Lead) até o fechamento do negócio — com foco em
identificar por que o funil vaza, quais canais realmente performam, e
quais perfis de vendedor merecem mais investimento comercial.

---

## 📌 Pergunta de Negócio

> O funil de aquisição de vendedores está convertendo bem, mas a empresa
> sabe explicar **por quê**? E, entre os vendedores que fecham negócio,
> todos merecem o mesmo esforço comercial?

Este projeto responde isso combinando três frentes: **growth** (funil e
canais de aquisição), **CRM** (performance de time comercial) e
**segmentação de clientes** (personas de vendedor por valor).

---

## 🗂️ Dados

| Arquivo | Linhas | Descrição |
|---|---|---|
| `olist_marketing_qualified_leads_dataset.csv` | 8.000 | Leads que solicitaram contato (jun/2017–mai/2018): data de contato, canal de origem, landing page |
| `olist_closed_deals_dataset.csv` | 842 | Negócios fechados: vendedor, SDR/SR responsável, segmento de negócio, tipo de lead, receita declarada |

Fonte: [Marketing Funnel by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist)

---

## 🔧 Metodologia

1. **Limpeza e preparação** — conversão de tipos, tratamento de nulos como categoria própria (não descarte), remoção de colunas com preenchimento abaixo de 8%
2. **EDA temporal e de canal** — volume de leads por mês, por canal, por landing page
3. **Funil de conversão** — taxa de conversão por canal, cruzada com volume (não isolada)
4. **Teste de hipótese** — investigação da origem `unknown` via distribuição por SDR
5. **Segmentação (clustering)** — K-Means sobre atributos categóricos de vendedor, para formar personas
6. **Tradução em recomendação de negócio** — cada achado técnico vira uma ação priorizada

---

## 💡 Insights em Formato de Negócio

Cada achado abaixo segue a lógica que separa quem só consulta dado de quem
pensa como analista de growth: **pergunta de negócio → métrica certa → resposta**.

### 1. "Por que temos leads convertendo bem, mas não sabemos de onde eles vêm?"
- **Métrica:** atribuição de canal / qualidade de tracking
- **Achado:** a origem `unknown` representa **14,5%** da base (1.159 leads) e tem a
  **maior taxa de conversão de todas (16,6%)** — volume grande demais pra ser ruído
- **Hipótese testada e refutada:** poderia ser prospecção ativa de SDRs
  específicos, não capturada por UTM. Comparando a participação de cada
  SDR dentro de `unknown` vs. sua participação no total geral de deals, a
  diferença foi pequena (~1–2 pontos percentuais) — os mesmos SDRs de
  maior volume geral aparecem em `unknown` de forma proporcional, não
  desproporcional
- **Resposta certa:** o problema é **falha de rastreamento de origem no
  CRM/formulário**, não um canal escondido. Corrigir a captura de UTM é
  a ação certa — redirecionar budget de canal com base nisso seria erro

### 2. "Todo canal de aquisição merece o mesmo investimento?"
- **Métrica:** conversão segmentada por canal, cruzada com volume
- **Achado:** `email` converte a apenas **3,0%**, bem abaixo da média
  (11,8%); `organic_search` e `paid_search` combinam bom volume com boa
  conversão (~12%) e sustentam a maior parte dos fechamentos absolutos
- **Resposta certa:** realocar orçamento — reduzir aposta em `email` (ou
  revisar nutrição/qualidade de lista) e escalar `organic_search`/`paid_search`

### 3. "Todo vendedor fechado merece o mesmo esforço comercial?"
- **Métrica:** segmentação por valor (clustering), não média geral da base
- **Achado:** um clustering K-Means sobre `business_segment`, `lead_type`
  e `business_type` revelou personas de vendedor com receita média muito
  diferente entre si — os clusters de maior ticket médio são também os
  de menor volume, um padrão clássico de growth (muito lead de baixo
  ticket, pouco lead de alto ticket)
- **Resposta certa:** priorizar tempo de SDR/SR pras personas de maior
  ticket médio, em vez de distribuir esforço comercial igualmente por
  toda a carteira

### 4. "Por que 94,65% da base declara receita mensal zero?"
- **Métrica:** qualidade do dado coletado no formulário/CRM
- **Achado:** `declared_monthly_revenue` tem quase zero variância na
  maior parte da base — por isso foi **excluída da entrada do
  clustering** (usada só para descrever os clusters depois de formados,
  não para defini-los)
- **Resposta certa:** investigar se é falha de design do formulário
  (campo opcional, sem incentivo de preenchimento) antes de assumir que
  é ausência real de faturamento — é um risco de decisão de negócio
  baseada em dado ruim, não necessariamente um fato sobre os vendedores

---

## ✅ Recomendações Práticas

| Prioridade | Ação | Métrica de acompanhamento |
|---|---|---|
| 🔴 Alta | Corrigir rastreamento de UTM/origem no CRM | % de leads em `unknown` |
| 🔴 Alta | Priorizar SDR/SR pras personas de maior ticket | Receita média por persona |
| 🟡 Média | Revisar nutrição/qualidade de lista do canal `email` | Taxa de conversão por canal |
| 🟡 Média | Escalar investimento em `organic_search` / `paid_search` | Volume de deals fechados por canal |
| 🟢 Baixa | Investigar causa da alta taxa de receita zero declarada | % de `declared_monthly_revenue = 0` |

---

## 📊 Visualizações

- Volume de leads por mês e por canal (sazonalidade da aquisição)
- Taxa de conversão por canal, com volume
- Ranking de SDR/SR por receita fechada, evolução mensal
- Receita média declarada por persona de vendedor (clustering)

---

## ⚠️ Limitações e Próximos Passos

- O dataset termina no momento do fechamento do negócio — não há dado de
  comportamento do vendedor **depois** de entrar na plataforma. O
  próximo passo natural, se houvesse esse dado, seria **retenção/churn**:
  o vendedor continua ativo e vendendo após 3, 6, 12 meses?
- Nenhum teste estatístico formal de significância foi aplicado à
  diferença de conversão entre canais — a leitura de "diferença real"
  se apoiou em comparação de volume, não em teste de hipótese formal
  (próximo passo natural: qui-quadrado ou teste de proporções)
- `declared_monthly_revenue` como está coletada hoje não é confiável o
  suficiente para orientar decisão financeira — precisaria de auditoria
  na fonte antes de qualquer uso em produção

---

## 🛠️ Stack Técnica

- **Python 3.11**
- **Pandas** — leitura, limpeza e agregação dos dados
- **Matplotlib** — visualizações (séries temporais, rankings)
- **Scikit-learn** — segmentação de vendedores (`KMeans`, `StandardScaler`)
- **NumPy** — suporte numérico (transformação de escala)

## ▶️ Como Rodar

```bash
git clone <https://github.com/joao-jose-ros/marketing_funnel.git>
cd marketing-funnel-olist
pip install -r requirements.txt
jupyter notebook marketing_funnel.ipynb
```

Os dois arquivos `.csv` precisam estar na mesma pasta do notebook (ou
ajuste os caminhos de `pd.read_csv` nas primeiras células).

---

## 📁 Estrutura do Projeto

```
marketing-funnel-olist/
├── marketing_funnel.ipynb
├── olist_marketing_qualified_leads_dataset.csv
├── olist_closed_deals_dataset.csv
├── requirements.txt
├── .gitignore
└── README.md
```


## 👤 Autor
**João José R. O. Silva**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-João%20José-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joao-jose-ribeiro-oliveira-silva/
