# Desenvolvimento de dashboard

## 1. Escopo do Desafio

O objetivo deste projeto é transformar uma base de dados bruta de vendas de carros de uma empresa simulada em um painel visual (Dashboard) que permita a tomada de decisões estratégicas baseadas em dados (Data Driven).

---

## 2. Coleta e Tratamento de Dados (ETL)

Esta etapa foca na preparação da base para garantir a integridade da análise.

### 2.1. Obtenção e Ingestão

* **Fonte de Dados:** Base de dados fictícia (`.csv`) contendo histórico de vendas de automóveis.
* **Ajuste Inicial:** Modificação da estrutura do arquivo `.csv` para garantir que os delimitadores separem os dados nas colunas corretas (Texto para Colunas).

### 2.2. Processamento no Power Query

* **Carregamento:** Importação dos dados tabulados para o ambiente do Power Query no Excel.
* **Limpeza (Data Cleaning):**
  * Identificação e remoção de valores nulos ou inconsistentes.
  * Exclusão de colunas irrelevantes que não agregam valor às perguntas de negócio.
* **Tipagem:** Conversão de formatos de dados (ex: transformar colunas de texto em *Data*, *Moeda* ou *Número Inteiro* conforme necessário).

---

## 3. Planejamento Estratégico

### 🎯 Objetivo Principal

**Verificar as tendências globais de vendas de automóveis para identificar oportunidades de mercado e perfil de consumo.**

---

## 4. Definição de OKRs, KPIs e Perguntas de Negócio (PNs)

Abaixo está a estrutura lógica utilizada para o desenvolvimento das visualizações.

### 👥 OKR 1: Analisar o Perfil do Consumidor (Demográfico)

*Foco: Entender quem é o cliente e suas preferências.*

* **KPI 1: Renda Média Anual por Gênero**
  * *PN 1:* Qual é a renda média anual dos compradores separada por gênero?
  * *Visual:* Gráfico de Colunas (Comparativo).
* **KPI 2: Preferência de Motor por Gênero**
  * *PN 2:* Existe diferença na escolha da motorização entre homens e mulheres?
  * *Visual:* Gráfico de Colunas Empilhadas.
* **KPI 3: Preferência de Estilo de Corpo por Gênero**
  * *PN 3:* Qual tipo de carroceria (SUV, Sedan, Hatch) é a favorita de cada gênero?
  * *Visual:* Gráfico de Colunas Empilhadas.
* **KPI 4: Preferência de Cor por Gênero**
  * *PN 4:* Quais são as cores mais populares entre os diferentes gêneros?
  * *Visual:* Gráfico de Colunas Empilhadas.

### 🌎 OKR 2: Analisar Performance Regional e de Mercado

*Foco: Identificar onde as vendas ocorrem e a estrutura de preços dos produtos.*

* **KPI 1: Volume de Vendas e Ticket Médio por Região**
  * *PN 1:* Qual a quantidade de carros vendidos em cada região?
  * *PN 2:* Qual é o preço médio praticado em cada região?
  * *Visual:* Gráfico de Combinação (Colunas para Volume + Linha para Preço).
* **KPI 2: Distribuição de Preços por Categoria (Estilo)**
  * *PN 3:* Qual a variação de preço (Mínimo, Médio e Máximo) dentro de cada estilo de carro (SUV, Sedan, etc.)?
  * *Visual:* Gráfico de Colunas Agrupadas (Mín/Méd/Máx).

### 📈 OKR 3: Monitorar Saídas e Resultados Gerais (Executivo)

*Foco: Acompanhar os grandes números e rankings de vendas.*

* **KPI 1: Indicadores Macroeconômicos (Big Numbers)**
  * *PN 1:* Qual foi a Receita Total gerada?
  * *PN 2:* Quantos carros foram vendidos no total?
  * *PN 3:* Qual é o Ticket Médio global da empresa?
  * *Visual:* Cartões (Scorecards).
* **KPI 2: Ranking de Produtos (Modelos)**
  * *PN 4:* Quais são os 10 modelos de carros mais vendidos?
  * *Visual:* Gráfico de Barras Horizontais.
* **KPI 3: Market Share (Fabricantes)**
  * *PN 5:* Quais são as 5 empresas/marcas com maior volume de vendas?
  * *Visual:* Gráfico de Barras Horizontais.

---

## 5. Ferramentas Utilizadas

* **Microsoft Excel:** Manipulação de dados e criação de gráficos.
* **Power Query:** Tratamento e ETL.
* **Conceitos:** OKR (Objectives and Key Results), KPI (Key Performance Indicators) e Storytelling de Dados.
