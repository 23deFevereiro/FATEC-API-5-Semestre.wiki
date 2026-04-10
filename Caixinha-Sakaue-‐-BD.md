# Descrição do Modelo Dimensional de Projetos (Em andamento)

Este modelo utiliza o esquema **Estrela (Star Schema)** , otimizado para análises de desempenho e custos, com foco na imutabilidade dos registros de transação (`Fato_Projeto`) e na captura do estado do projeto ao longo do tempo, considerando tanto horas trabalhadas quanto materiais empenhados.

<img width="587" height="432" alt="image" src="https://github.com/user-attachments/assets/53e13508-cb5c-4494-bf1c-9f367f4d99da" />

---

## 📊 Modelo Dimensional - Fato Projeto (Star Schema)

Este documento descreve o modelo dimensional responsável por armazenar informações consolidadas sobre **projetos, horas trabalhadas e materiais empenhados** em um **Data Warehouse Estrela**.

O modelo segue a abordagem **estrela (star schema)**, tendo uma **tabela fato central** e **dimensões auxiliares** que funcionam como filtros e eixos de análise.

---

## 🎯 Objetivo

O objetivo da **Fato Projeto** é permitir consultas analíticas sobre:

- **Horas trabalhadas** por projeto, programa, funcionário e período
- **Custos acumulados** (mão de obra + materiais)
- **Consumo de materiais** por projeto
- **Desempenho de fornecedores** e lead times
- **Evolução temporal** (burnup) de horas e custos

Considerando diversas combinações de filtros — como **projeto**, **programa**, **material**, **fornecedor** e **intervalo temporal**.

Este modelo permite a geração de dashboards dinâmicos e agregações eficientes, aproveitando índices estratégicos e consultas otimizadas.

---

## 🧮 Tabelas

### **1️⃣ Tabela Fato: `Fato_Projeto`**

Contém os dados quantitativos e métricas que serão analisados, registrando eventos atômicos de **horas trabalhadas** e **materiais empenhados**.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | INTEGER | Identificador único do registro de fato |
| `data_referencia` | DATE | Data do evento (hora trabalhada ou empenho) |
| `projeto_id` | INTEGER | Chave estrangeira para `Dim_Projeto` |
| `programa_id` | INTEGER | Chave estrangeira para `Dim_Programa` |
| `material_id` | INTEGER | Chave estrangeira para `Dim_Material` (NULL para horas) |
| `fornecedor_id` | INTEGER | Chave estrangeira para `Dim_Fornecedor` (NULL para horas) |
| `tempo_id` | INTEGER | Chave estrangeira para `Dim_Tempo` |
| `horas_trabalhadas` | DECIMAL(10,2) | Quantidade de horas trabalhadas (0 para materiais) |
| `custo_horas` | DECIMAL(10,2) | Custo calculado: `horas_trabalhadas × custo_hora_do_projeto` |
| `quantidade_material` | INTEGER | Quantidade de material empenhado (0 para horas) |
| `custo_materiais` | DECIMAL(10,2) | Custo calculado: `quantidade_material × custo_estimado_material` |
| `custo_total` | DECIMAL(10,2) | Soma automática: `custo_horas + custo_materiais` |
| `tipo_registro` | VARCHAR(20) | Classificação do registro: `'HORA'` ou `'MATERIAL'` |
| `origem_id` | INTEGER | ID original da tabela fonte (rastreabilidade) |

> 💡 **Diferencial do modelo:** A tabela fato armazena eventos atômicos, permitindo consultas de acumulação (burnup) e análises multidimensionais com alta performance.

---

### **2️⃣ Dimensões**

Cada **dimensão representa um filtro selecionável** nas análises do Data Warehouse. Exemplo: ao gerar um dashboard, o usuário pode filtrar por **projeto**, **programa**, **material**, **fornecedor** ou **intervalo de tempo**.

| Dimensão | Chave | Filtro que representa |
|----------|-------|----------------------|
| `Dim_Projeto` | `projeto_id` | Projeto selecionado |
| `Dim_Programa` | `programa_id` | Programa selecionado (ex: MANSUP, MANSUP-ER, MAX 1.2 AC) |
| `Dim_Material` | `material_id` | Material utilizado no projeto |
| `Dim_Fornecedor` | `fornecedor_id` | Fornecedor do material |
| `Dim_Tempo` | `tempo_id` | Intervalo temporal da análise (dia, mês, trimestre, ano) |

---

## 🧠 Lógica de Cálculo

A carga da **Fato Projeto** combina as dimensões e realiza a agregação dos eventos com base nas combinações possíveis entre:

- Projeto (`Dim_Projeto`)
- Programa (`Dim_Programa`)
- Material (`Dim_Material`)
- Fornecedor (`Dim_Fornecedor`)
- Tempo (`Dim_Tempo`)

---

### ⚙️ Benefícios do Snowflake neste Modelo

| Benefício | Descrição |
|-----------|-----------|
| Simplicidade das consultas | Poucos JOINS entre tabelas, facilitando a escrita de queries |
| Desempenho analítico | Índices estratégicos e tabela fato enxuta para agregações rápidas |
| Facilidade de entendimento | Estrutura intuitiva para negócio, facilitando manutenção |
| Escalabilidade | Suporta até milhões de registros na tabela fato |
| Suporte a drill-down | Filtros por tempo, projeto, fornecedor funcionam perfeitamente |
| Rastreabilidade | Campo origem_id permite rastrear dados até as tabelas fonte |