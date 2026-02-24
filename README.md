
Com orquestração feita pelo **Airflow** e toda a infraestrutura rodando em **Docker**, garantindo reprodutibilidade e isolamento.

---

## 🔌 Fonte de Dados

- **API**: [Finnhub](https://finnhub.io/)
- Dados de mercado financeiro (cotações, variações de preço, timestamps)
- Ingestão contínua em formato de eventos

---

## 🧩 Componentes do Pipeline

### 📡 Kafka — Data Streaming
- Responsável por ingerir eventos de mercado em tempo real
- Desacopla a ingestão do processamento
- Garante escalabilidade e resiliência

### 🪣 MinIO — Data Lake (Bronze)
- Simula um bucket S3
- Armazena dados brutos e históricos
- Permite reprocessamento e auditoria
- Representa a **camada Bronze**

### ❄️ Snowflake — Data Warehouse
- Armazena e processa dados analíticos
- Implementa o padrão **Medallion Architecture**:
  - **Raw**: dados brutos carregados do MinIO
  - **Cleaned (Silver)**: dados limpos e tipados
  - **Gold**: dados prontos para consumo analítico

### 🔄 dbt — Data Transformation
- Transformações em SQL versionado
- Criação de modelos analíticos
- Documentação e testes de dados
- Responsável por construir a camada **Gold**

### 🎼 Airflow — Orquestração
- Controla a ordem de execução do pipeline
- Garante dependências corretas
- Facilita reprocessamento e observabilidade

### 📊 Power BI — Visualização
- Consome dados da camada Gold
- Dashboards e análises de mercado
- Fecha o ciclo do evento ao insight

---

## 🥇 Camada GOLD — Modelos Analíticos

A camada **Gold** concentra dados com intenção de uso, não apenas dados limpos.

### 🕯️ Candles Diários (OHLC)
- Open, High, Low, Close por ativo
- Linha de tendência diária
- Últimos 12 dias por símbolo
- Base para análise histórica e Machine Learning

### ⚡ Snapshot de Preço Atual
- Último preço conhecido por ativo
- Variação absoluta e percentual
- Representa o **estado atual do mercado**

### 📉 Volatilidade e Risco
- Preço médio do último dia
- Volatilidade histórica (desvio padrão)
- Volatilidade relativa (normalizada)
- Métricas prontas para análise de risco e features de ML

---

## 🐳 Infraestrutura (Docker)

Toda a stack roda em containers Docker:

- Kafka + Zookeeper
- MinIO
- Airflow (webserver + scheduler)
- Postgres (metadados do Airflow)

Isso garante:
- Ambiente reproduzível
- Facilidade de setup
- Proximidade com cenários reais de produção

---

## 🎯 Objetivos do Projeto

- Demonstrar um pipeline moderno de dados em tempo real
- Integrar streaming, batch e analytics
- Aplicar boas práticas de engenharia de dados
- Criar uma base sólida para análises e Machine Learning
- Mostrar domínio de arquitetura, não apenas de ferramentas

---

## 🚀 Possíveis Extensões

- Incremental models no dbt
- Testes de qualidade e freshness
- Feature store explícita
- Integração com modelos de ML
- Deploy em cloud (AWS / GCP)

---

## 🧠 Autor

Projeto desenvolvido com foco em aprendizado profundo de **engenharia de dados**, arquitetura e integração de tecnologias modernas.

