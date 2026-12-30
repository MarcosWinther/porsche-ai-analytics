# 🏎️ Porsche AI Analytics

<!-- Crédito da imagem de capa: Unsplash — https://unsplash.com/pt-br/fotografias/cupe-preto-estacionado-perto-do-predio-kjozrvqXnuY?utm_source=unsplash&utm_medium=referral&utm_content=creditShareLink -->
<p align="center">
  <img src=".github/assets/img/porsche.jpg" alt="Cupê Porsche preto estacionado perto de um prédio" width="100%">
</p>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00B4D6?style=for-the-badge)](https://delta.io/)
[![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-8A2BE2?style=for-the-badge)](./LICENSE)

Análise de ponta a ponta de dados de vendas da Porsche construída no **Databricks**: arquitetura medallion (Bronze → Silver → Gold), modelo dimensional em estrela no **Unity Catalog** e quatro dashboards analíticos com **Matplotlib** e **Seaborn** — da ingestão do Excel bruto à análise, sem depender de ferramenta externa de BI.

<br>

## 📌 Índice

* [Sobre o projeto](#-sobre-o-projeto)
* [Arquitetura](#%EF%B8%8F-arquitetura)
* [Stack tecnológica](#-stack-tecnol%C3%B3gica)
* [Estrutura do repositório](#%EF%B8%8F-estrutura-do-reposit%C3%B3rio)
* [Camadas do projeto](#-camadas-do-projeto)
  * [Bronze — Ingestão](#-bronze--ingest%C3%A3o)
  * [Silver — Transformação e qualidade](#%EF%B8%8F-silver--transforma%C3%A7%C3%A3o-e-qualidade)
  * [Gold — Star schema](#-gold--star-schema)
  * [Analytics — Dashboards](#-analytics--dashboards)
* [Regras de negócio](#-regras-de-neg%C3%B3cio)
* [Resultados](#-resultados)
* [Como executar](#-como-executar)
* [Dependências](#-depend%C3%AAncias)
* [Licença](#-licen%C3%A7a)
* [Autor](#%EF%B8%8F-autor)

<br>

## 📖 Sobre o projeto

O projeto simula o pipeline de dados de uma operação de vendas de veículos Porsche nos EUA, desde a planilha bruta até painéis executivos prontos para apresentação. Foram 100 vendas com 12 atributos de negócio (modelo, cliente, vendedor, localização, pagamento, status de entrega, data, preço e quilometragem).

Cada camada foi construída com regras explícitas de aceitação, validadas por checklists automatizados nos próprios notebooks — inclusive conciliação financeira e de contagens entre camadas.

<br>

## 🏗️ Arquitetura

```mermaid
flowchart LR
    A[Excel bruto<br/>data/raw/porsche_database.xlsx] -->|01_bronze_ingest_raw_data| B[(Bronze<br/>porsche_sales.bronze.raw_data)]
    B -->|02_silver_transform_data| C[(Silver<br/>porsche_sales.silver.sales_data)]
    M[Catálogo de modelos<br/>dim_porsche_models] --> C
    C -->|03_gold_dimensions| D[(Gold<br/>7 dimensões)]
    D -->|04_gold_fact_sales| E[(Gold<br/>fact_sales)]
    E -->|05_gold_aggregations| F[(Gold<br/>6 agregações)]
    E --> G{{notebooks/analytics}}
    D --> G
    F --> G
    G --> H[📊 4 dashboards<br/>Matplotlib + Seaborn]
```

<br>

## 🧰 Stack tecnológica

| Tecnologia | Responsabilidade |
| --- | --- |
| Databricks Notebooks | Desenvolvimento, execução e documentação |
| Unity Catalog | Governança das tabelas (catálogo `porsche_sales`) |
| PySpark | Processamento e transformação dos dados |
| Delta Lake | Armazenamento de todas as camadas |
| Spark SQL | Consultas analíticas |
| Pandas | Preparação dos dados para visualização |
| Matplotlib | Construção dos gráficos e composição dos painéis |
| Seaborn | Análises estatísticas e visualizações complementares |

> Matplotlib e Seaborn produzem visualizações **estáticas**: os painéis combinam vários gráficos, mas sem filtros interativos como no Power BI — o que não é problema para o escopo atual. Como as tabelas Gold já estão prontas e comentadas no Unity Catalog, conectar o Power BI depois exigiria apenas apontar o conector.

<br>

## 🗂️ Estrutura do repositório

```text
porsche-ai-analytics/
├── LICENSE
├── README.md
├── .gitignore
├── requirements.txt
├── .github/
│   └── assets/
│       └── img/
│           └── porsche.jpg              # imagem de capa (Unsplash)
├── data/
│   └── raw/
│       └── porsche_database.xlsx      # dataset original de vendas (100 registros)
└── notebooks/
    ├── 01_bronze_ingest_raw_data.ipynb
    ├── 02_silver_transform_data.ipynb
    ├── 03_gold_dimensions.ipynb
    ├── 04_gold_fact_sales.ipynb
    ├── 05_gold_aggregations.ipynb
    └── analytics/
        ├── 01_sales_overview.ipynb
        ├── 02_porsche_models.ipynb
        ├── 03_geographical_analysis.ipynb
        └── 04_sales_performance.ipynb
```

<br>

## 🧱 Camadas do projeto

<br>

### 🥉 Bronze — Ingestão

Notebook `01_bronze_ingest_raw_data.ipynb` — primeira parada do dado bruto, sem transformação de negócio:

* Leitura do Excel original (via `openpyxl`) e persistência em Delta na tabela `porsche_sales.bronze.raw_data`;
* 100 vendas com 12 colunas de negócio carregadas como string (camada raw preserva o dado como chegou);
* Metadados de ingestão (timestamp) em todas as linhas para rastreabilidade;
* Reprocessamento idempotente (não duplica).

<br>

### 🥈 Silver — Transformação e qualidade

Notebook `02_silver_transform_data.ipynb` — tipagem, padronização e regras de qualidade:

* **Tabelas**: `sales_data` (100 linhas), `quarantine` (0 — nenhum problema impeditivo), `quality_issues` (39) e `dim_porsche_models` (catálogo com 40 modelos reais da linha Porsche);
* **Regra central — nada é descartado**: as 39 datas inválidas (fora do intervalo 2024-01-01 → hoje) permanecem como NULL com `_quality_flag`, sem descartar a linha nem afetar os demais campos;
* A quarentena separa apenas problemas impeditivos; falhas não impeditivas ficam sinalizadas na tabela principal;
* Distinção `model_family` (família, ex.: Macan) × `porsche_model` (versão específica, ex.: Macan GTS);
* Checklist de aceite com 14 itens — **14/14 aprovados**.

<br>

### 🥇 Gold — Star schema

Notebooks `03_gold_dimensions.ipynb` (dimensões), `04_gold_fact_sales.ipynb` (fato) e `05_gold_aggregations.ipynb` (agregações).

**Modelo dimensional (star schema):**

| Tabela | Registros | Papel |
| --- | --- | --- |
| `fact_sales` | 100 | 1 linha por venda (granularidade `sale_id`) |
| `dim_date` | 1.096 | Calendário 2024-01-01 → hoje + membro desconhecido (`date_key = -1`) |
| `dim_vehicle` | 66 | Modelos, famílias e ano |
| `dim_customer` | 94 | Clientes |
| `dim_salesperson` | 70 | Vendedores |
| `dim_location` | 79 | Cidades e estados |
| `dim_payment` | 9 | Métodos de pagamento |
| `dim_delivery_status` | 10 | Status de entrega |
| `agg_sales_monthly` | 32 | Vendas e valores por mês |
| `agg_sales_by_vehicle` | 40 | Vendas por modelo |
| `agg_sales_by_location` | 79 | Vendas por cidade/estado |
| `agg_sales_by_salesperson` | 70 | Vendas por vendedor |
| `agg_sales_by_payment` | 9 | Vendas por método de pagamento |
| `agg_sales_by_status` | 10 | Vendas por status de entrega |

**As 12 etapas de desenvolvimento:** 01 modelo dimensional → 02-08 dimensões (date, vehicle, customer, salesperson, location, payment, delivery_status) → 09 fato → 10 validação de relacionamentos → 11 persistência Delta → 12 consumo analítico (SQL e Power BI).

**Regras de qualidade validadas na Gold:**

1. Chave primária da fato sem duplicidades;
2. Chaves das dimensões únicas e não nulas;
3. Integridade referencial — toda chave estrangeira resolve na dimensão;
4. Granularidade de 1 linha por venda;
5. Valores financeiros conciliados com a Silver, respeitando os filtros de negócio;
6. Contagem de linhas conciliada com a Silver;
7. Status válidos e consistentes entre fato e dimensão;
8. Datas válidas relacionadas ao calendário;
9. Processamento repetível sem duplicar (regravação comprovada como teste de idempotência).

**Decisões de design:**

* Chaves substitutas determinísticas (`row_number` sobre valores distintos) — reprocessamento estável;
* Chave especial de data desconhecida (`date_key = -1`) para as 39 vendas sem data válida — transparência em vez de omissão;
* Agregações derivam da fato e **não a substituem**;
* Toda tabela com comentários registrados no Unity Catalog;
* Valores monetários em `DECIMAL(12,2)`.

<br>

### 📊 Analytics — Dashboards

Quatro dashboards na pasta `notebooks/analytics/`, todos lendo **exclusivamente das tabelas Gold** (Spark SQL agrega, pandas só prepara a visualização):

| Notebook | Indicadores | Gráficos |
| --- | --- | --- |
| `01_sales_overview` | Quantidade total de vendas, valor total, preço médio, vendas por mês, distribuição por status | Indicadores KPI, linha temporal e barras |
| `02_porsche_models` | Modelos mais vendidos, famílias com maior volume, preço médio por modelo, distribuição por ano do veículo | Barras horizontais, barras agrupadas e boxplot |
| `03_geographical_analysis` | Vendas por estado, estados com maior valor comercial, cidades com maior volume | Barras horizontais, mapa coroplético e ranking |
| `04_sales_performance` | Vendas por vendedor, métodos de pagamento, status das entregas, vendas canceladas e pendentes | Barras, gráfico de rosca e barras empilhadas |

**Regras de visualização aplicadas:**

* **Seaborn** para explorar distribuições e relações estatísticas (boxplot, heatmap); **Matplotlib** para a composição final dos painéis (linhas, barras horizontais, rosca, KPIs);
* Identidade visual compartilhada entre os painéis: paleta `crest`, cores fixas para concluídas (verde), canceladas (vermelho) e desconhecido (cinza);
* Valores monetários sempre formatados em `US$` com separador de milhar;
* As 39 vendas sem data válida aparecem como "Desconhecido" nos gráficos temporais — nunca omitidas;
* A regra comercial (valor total ≠ faturamento) aparece nos KPIs do painel executivo;
* Mapa coroplético com GeoPandas (GeoJSON público dos EUA) e fallback automático para heatmap do Seaborn;
* Insights com números reais registrados ao final de cada notebook.

<br>

## 💼 Regras de negócio

1. **Valor total não é faturamento realizado** — as vendas são separadas em registradas, concluídas (Delivered) e canceladas (Cancelled);
2. **Nada é descartado** — dados inválidos permanecem sinalizados (`_quality_flag` na Silver, `date_key = -1` na Gold), garantindo rastreabilidade de ponta a ponta;
3. **Conciliação obrigatória** — contagens e valores financeiros da Gold precisam bater com a Silver, respeitando os filtros de negócio;
4. **Agregações servem ao consumo** — derivam da fato e não a substituem.

<br>

## 📈 Resultados

**KPIs gerais (100 vendas registradas):**

| Indicador | Valor |
| --- | --- |
| Total de vendas registradas | 100 |
| Valor total registrado | US$ 12.827.800,50 |
| Preço médio dos veículos | US$ 128.278,00 |
| Valor das vendas concluídas (Delivered) | US$ 5.078.800,50 |
| Valor das vendas canceladas | US$ 625.250,00 |
| Vendas sem data válida (origem) | 39 |

**Destaques das análises:**

* **Modelos** — a família 911 lidera em volume e valor (23 vendas, US$ 4.272.700,00), seguida por Cayenne (18), Macan (17) e Taycan (16); o topo de preço médio é todo da família 911: 911 GT3 RS (US$ 286.500), 911 Dakar (US$ 270.200) e 911 Turbo S (US$ 242.100);
* **Geografia** — Texas (14 vendas, US$ 2.023.400,50) e Califórnia (16 vendas, US$ 1.973.350,00) concentram cerca de 31% do valor comercial; Atlanta é a cidade com maior volume (3 vendas);
* **Comercial** — Patrick Wood lidera em volume (3 vendas, com 70 vendedores para 100 vendas); Wire Transfer domina os pagamentos (26%), seguido por Credit Card (15%) e Financing (13%);
* **Status** — Delivered (41) e Pending (17) lideram a distribuição; as 7 vendas canceladas somam US$ 625.250,00.

<br>

## ▶️ Como executar

1. Workspace Databricks com Unity Catalog habilitado (permissões para criar o catálogo `porsche_sales`);
2. Execute os notebooks **em ordem**: `01` → `02` (Bronze/Silver), `03` → `04` → `05` (Gold) e por fim os 4 dashboards em `analytics/`;
3. As células `%pip` instalam automaticamente as dependências ausentes (`openpyxl` na Bronze, `seaborn` nos dashboards);
4. Os notebooks são idempotentes: podem ser reexecutados sem duplicar dados;
5. As tabelas finais ficam em `porsche_sales.bronze`, `porsche_sales.silver` e `porsche_sales.gold`.

<br>

## 📦 Dependências

As dependências estão listadas em [`requirements.txt`](./requirements.txt). No Databricks, PySpark, Pandas, Matplotlib e Delta Lake já vêm no runtime; `openpyxl` e `seaborn` são instalados pelas células `%pip` dos próprios notebooks.

<br>

## 📄 Licença

Distribuído sob a licença MIT. Consulte [LICENSE](./LICENSE) para mais informações.

<br>

## 👨‍💻 Autor

<p>
    <img 
      align=left 
      margin=10 
      width=80 
      src="https://avatars.githubusercontent.com/u/44624583?v=4"
    />
    <p>&nbsp&nbsp&nbspMarcos Winther<br>
    &nbsp&nbsp&nbsp
    <a href="https://github.com/MarcosWinther">
    GitHub</a>&nbsp;|&nbsp;
    <a href="https://www.linkedin.com/in/marcoswinthersilva/">LinkedIn</a>
    </p>
</p>
<br/><br/>

---

⌨️ com 💜 por [Marcos Winther](https://github.com/MarcosWinther)
<br>

> ⭐ Se este projeto te ajudou ou foi interessante, considere dar uma estrela no repositório!