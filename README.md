![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Clustering-F7931E?logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?logo=plotly&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

# Marketing Funnel Olist — Growth, CRM & Segmentação de Vendedores

Análise do funil de aquisição de vendedores da Olist, do primeiro contato
até o fechamento do negócio. O objetivo foi entender onde o funil perde
informação, quais canais realmente trazem resultado, e se todos os
vendedores que fecham negócio merecem o mesmo nível de atenção comercial.

---

## Pergunta de Negócio

O funil converte razoavelmente bem, mas isso não significa que a empresa
sabe explicar o porquê. E entre os vendedores que fecham negócio, será
que todos merecem o mesmo esforço do time comercial? Este projeto tenta
responder isso olhando pra três frentes: o funil de aquisição (growth),
a performance do time comercial (CRM) e o perfil dos vendedores que
fecham negócio (segmentação).

---

## Dados

| Arquivo | Linhas | Descrição |
|---|---|---|
| `olist_marketing_qualified_leads_dataset.csv` | 8.000 | Leads que solicitaram contato (jun/2017–mai/2018): data de contato, canal de origem, landing page |
| `olist_closed_deals_dataset.csv` | 842 | Negócios fechados: vendedor, SDR/SR responsável, segmento de negócio, tipo de lead, receita declarada |

Fonte: [Marketing Funnel by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist)

---

## Metodologia

1. Limpeza e preparação dos dados — conversão de tipos, tratamento de nulos como categoria própria em vez de descarte, remoção de colunas com preenchimento abaixo de 8%
2. Análise exploratória temporal e por canal — volume de leads por mês, por canal, por landing page
3. Funil de conversão — taxa de conversão por canal, olhando volume junto, não só a taxa isolada
4. Teste de uma hipótese sobre a origem `unknown`, comparando sua distribuição por SDR
5. Segmentação de vendedores com K-Means sobre atributos categóricos, formando personas
6. Tradução de cada achado técnico numa recomendação de negócio

---

## Insights em Formato de Negócio

Cada achado abaixo segue o formato pergunta → métrica → resposta, pra
deixar claro o raciocínio por trás de cada recomendação.

### 1. Por que temos leads convertendo bem, mas não sabemos de onde eles vêm?

A origem `unknown` representa 14,5% da base (1.159 leads) e tem a maior
taxa de conversão entre todos os canais, 16,6% — volume grande demais
pra tratar como ruído.

A primeira hipótese foi que isso pudesse ser prospecção ativa de alguns
SDRs específicos, sem UTM pra rastrear. Testando: comparei a participação
de cada SDR dentro de `unknown` com a participação dele no total geral de
deals, e a diferença ficou pequena, em torno de 1 a 2 pontos percentuais.
Os SDRs de maior volume geral aparecem em `unknown` de forma proporcional,
não desproporcional — então essa hipótese caiu.

O quadro que fica é mais simples: parece ser falha de rastreamento de
origem no CRM ou no formulário, e a recomendação é corrigir a captura de
UTM, não redirecionar orçamento de canal com base nesse número.

### 2. Todo canal de aquisição merece o mesmo investimento?

`email` converte só 3,0%, bem abaixo da média geral de 11,8%. Já
`organic_search` e `paid_search` combinam bom volume com boa conversão
(por volta de 12%) e sustentam a maior parte dos fechamentos.

Faz sentido realocar orçamento: reduzir aposta em `email` (ou revisar a
nutrição e a qualidade da lista) e escalar `organic_search` e
`paid_search`.

### 3. Todo vendedor fechado merece o mesmo esforço comercial?

Rodei um clustering K-Means sobre `business_segment`, `lead_type` e
`business_type`, e as personas resultantes têm receita média bem
diferente entre si. Curiosamente, os clusters de ticket mais alto também
são os de menor volume — um padrão comum em growth: muito lead de baixo
ticket, pouco lead de alto ticket.

Isso indica priorizar o tempo de SDR/SR pras personas de maior ticket
médio, em vez de distribuir esforço igual pra toda a carteira.

### 4. Por que 94,65% da base declara receita mensal zero?

`declared_monthly_revenue` tem praticamente nenhuma variância na maior
parte da base, então ela saiu da entrada do clustering — entrou só depois,
pra descrever os clusters já formados, não pra definir os grupos.

Vale investigar se isso é falha de design do formulário (campo opcional,
sem incentivo pra preencher) antes de assumir que os vendedores realmente
não faturam nada. Tomar decisão de negócio em cima desse número, hoje, é
arriscado.

---

## Recomendações Práticas

| Prioridade | Ação | Métrica de acompanhamento |
|---|---|---|
| Alta | Corrigir rastreamento de UTM/origem no CRM | % de leads em `unknown` |
| Alta | Priorizar SDR/SR pras personas de maior ticket | Receita média por persona |
| Média | Revisar nutrição/qualidade de lista do canal `email` | Taxa de conversão por canal |
| Média | Escalar investimento em `organic_search` / `paid_search` | Volume de deals fechados por canal |
| Baixa | Investigar causa da alta taxa de receita zero declarada | % de `declared_monthly_revenue = 0` |

---

## Visualizações

- Volume de leads por mês e por canal (sazonalidade da aquisição)
- Taxa de conversão por canal, com volume
- Ranking de SDR/SR por receita fechada, evolução mensal
- Receita média declarada por persona de vendedor (clustering)

---

## Limitações e Próximos Passos

O dataset termina no momento do fechamento do negócio, então não há dado
sobre o comportamento do vendedor depois de entrar na plataforma. Se
existisse esse dado, o próximo passo natural seria olhar retenção e
churn: o vendedor continua ativo e vendendo depois de 3, 6, 12 meses?

Também não apliquei nenhum teste estatístico formal de significância na
diferença de conversão entre canais — a leitura se apoiou em comparação
de volume, não em um teste de hipótese formal como qui-quadrado. E
`declared_monthly_revenue`, do jeito que está coletada hoje, não é
confiável o suficiente pra orientar decisão financeira sem antes passar
por uma auditoria na fonte.

---

## Stack Técnica

- Python 3.11
- Pandas — leitura, limpeza e agregação dos dados
- Matplotlib — visualizações (séries temporais, rankings)
- Scikit-learn — segmentação de vendedores (`KMeans`, `StandardScaler`)
- NumPy — suporte numérico (transformação de escala)

## Como Rodar

```bash
git clone https://github.com/joao-jose-ros/marketing_funnel.git
cd marketing_funnel
pip install -r requirements.txt
jupyter notebook marketing_funnel.ipynb
```

Os dois arquivos `.csv` precisam estar na mesma pasta do notebook (ou
ajuste os caminhos de `pd.read_csv` nas primeiras células).

---

## Estrutura do Projeto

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
[![LinkedIn](https://img.shields.io/badge/LinkedIn-João%20José-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joao-jose-ribeiro-oliveira-silva/)
