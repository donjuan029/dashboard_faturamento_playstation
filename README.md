# 🎮 PlayStation Plus — Sales Dashboard

> **Desafio DIO** · Criação de Dashboard de Vendas no Excel  
> Transformando dados de assinaturas PS Plus em insights visuais acionáveis.

---

## 📌 Sobre o Projeto

Dashboard interativo de vendas desenvolvido no Microsoft Excel, com base em dados fictícios e realistas de assinaturas do **PlayStation Plus** (2024). O objetivo é organizar e visualizar as métricas de negócio com clareza, habilitando análise de desempenho e decisões orientadas por dados.

---

## 📂 Estrutura do Repositório

```
├── dashboard_playstation_finalizado.xlsx   # Dashboard completo com gráficos e análises
└── README.md                               # Este arquivo
```

---

## 🗃️ Sobre os Dados

Base fictícia gerada com **105 assinantes** distribuídos ao longo de 2024, cobrindo os três planos PlayStation Plus:

| Coluna | Descrição |
|---|---|
| Subscriber ID | ID único do assinante (PS0001…PS0105) |
| Name | Nome do assinante |
| Plan | Plano contratado (Essential / Extra / Premium) |
| Start Date | Data de início da assinatura (Jan–Dez 2024) |
| Auto Renewal | Renovação automática (Yes / No) |
| Subscription Price | Preço base mensal do plano (R$) |
| Subscription Type | Tipo de cobrança (Monthly / Quarterly / Annual) |
| EA Sports FC Pass | Possui EA Sports FC Season Pass (Yes / No) |
| EA Sports FC Pass Price | Valor do EA Sports FC Pass (R$) |
| Ubisoft+ Classics Pass | Possui Ubisoft+ Classics Pass (Yes / No) |
| Ubisoft+ Pass Price | Valor do Ubisoft+ Pass (R$) |
| Coupon Value | Desconto aplicado (R$) |
| Total Value | Valor total pago pelo assinante (R$) |

### Preços dos Planos

| Plano | Mensal | Trimestral | Anual |
|---|---|---|---|
| Essential | R$ 35 | R$ 105 | R$ 420 |
| Extra | R$ 60 | R$ 180 | R$ 720 |
| Premium | R$ 80 | R$ 240 | R$ 960 |

### Passes Extras

| Pass | Planos Elegíveis | Preço/Mês |
|---|---|---|
| EA Sports FC Season Pass | Extra, Premium | R$ 25 |
| Ubisoft+ Classics Pass | Premium | R$ 15 |

---

## 📊 Estrutura do Dashboard (Excel)

O arquivo `.xlsx` possui 5 abas:

### `Assets` — Paleta Visual
Define a identidade visual PlayStation utilizada em todo o projeto: azul marinho `#003087`, azul médio `#0070CC`, ciano `#00A8E0` e fundo dark `#0D0D2B`.

### `Bases` — Base de Dados
105 registros de assinantes fictícios com todas as 13 colunas descritas acima, formatados com alternância de cores e cabeçalho destacado.

### `Cálculos` — Perguntas de Negócio

| # | Pergunta | Resultado |
|---|---|---|
| ❶ | Faturamento total de planos anuais | **R$ 21.040,00** |
| ❷ | Faturamento anual por Auto Renovação | Yes: R$ 17.930 · No: R$ 3.110 |
| ❸ | Receita EA Sports FC Season Pass (por Plano) | **R$ 3.175,00** (Extra + Premium) |
| ❹ | Receita Ubisoft+ Classics Pass (por Plano) | **R$ 1.050,00** (Premium exclusivo) |

### `Dashboard` — Painel Visual

Painel completo com identidade visual PlayStation contendo:

**KPI Cards**
- 💰 Faturamento Total: **R$ 28.570**
- 👥 Total de Assinantes: **105**
- ⚽ Receita EA Sports FC Pass: **R$ 3.175**
- 🎮 Receita Ubisoft+ Classics: **R$ 1.050**

**Gráficos**
- 📊 Receita por Plano (Essential / Extra / Premium)
- 🥧 Distribuição por Tipo de Assinatura com percentuais (Monthly / Quarterly / Annual)
- 📊 Faturamento Anual por Renovação Automática (Sim / Não)
- 📊 Receita dos Passes Extras (EA Sports FC vs Ubisoft+)
- 📈 Tendência Mensal de Receita por Plano — Jan a Dez 2024 (linhas com marcadores)
- 📊 Faturamento Mensal Total — Jan a Dez 2024 (barras multicoloridas)

### `ChartData` — Dados dos Gráficos
Aba auxiliar com todos os dados que alimentam os 6 gráficos do Dashboard, organizados em blocos por tema. Mantida visível para garantir a correta renderização dos gráficos no Excel.

---

## 💡 Principais Insights

- O plano **Premium** lidera em receita total com **R$ 11.760** (41% do faturamento), apesar de ter o menor volume de assinantes (27)
- Assinaturas **Annual** representam **74% do faturamento total** (R$ 21.040 de R$ 28.570)
- **79% da receita anual** vem de assinantes com renovação automática ativa
- O **EA Sports FC Pass** está presente em assinantes Extra e Premium, acumulando R$ 3.175
- O **Ubisoft+ Classics Pass** é exclusivo do plano Premium, gerando R$ 1.050
- O pico de faturamento mensal ocorre em **Setembro** (R$ 3.805), seguido de perto por Novembro (R$ 3.680)

---

## 🚀 Como Reproduzir

1. Clone o repositório:
   ```bash
   git clone https://github.com/donjuan029/dio-playstation-dashboard
   cd dio-playstation-dashboard
   ```

2. Abra `dashboard_playstation_finalizado.xlsx` no **Microsoft Excel** (2016 ou superior)

3. Navegue pelas abas na seguinte ordem:
   - `Bases` → visualize os dados brutos
   - `Cálculos` → confira as análises de negócio
   - `Dashboard` → explore o painel visual completo

> **Nota:** Para melhor renderização dos gráficos e paleta de cores, utilize o Microsoft Excel. LibreOffice Calc e Google Sheets podem apresentar variações visuais.

---

## 🛠️ Tecnologias Utilizadas

- **Microsoft Excel** — Dashboard, gráficos e análises
- **Python 3** — Geração da base fictícia e automação da criação do `.xlsx`
- **pandas** — Manipulação e agregação dos dados
- **xlsxwriter** — Criação do arquivo Excel com posicionamento preciso de gráficos

---

## 👤 Autor

**Juan Cruz**  
Estudante de Engenharia de Software — UNICSUL  
Criador de Conteúdo — Don Games Tech  
[GitHub: @donjuan029](https://github.com/donjuan029)

---

*Desafio proposto pela [DIO — Digital Innovation One](https://www.dio.me/)*
