# Descrição do Modelo Dimensional de Projetos

Este modelo utiliza o esquema **Estrela (Star Schema)** , otimizado para análises de desempenho e custos, com foco na imutabilidade dos registros de transação (`Fato_Projeto` e `Fato_Compras`) e na captura do estado do projeto ao longo do tempo, considerando horas trabalhadas, materiais empenhados e pedidos de compra.

<img width="587" height="432" alt="image" src="https://github.com/user-attachments/assets/53e13508-cb5c-4494-bf1c-9f367f4d99da" />

---

## 📊 Modelo Dimensional - Star Schema (Completo)

Este documento descreve o modelo dimensional responsável por armazenar informações consolidadas sobre **projetos, horas trabalhadas, materiais empenhados e compras** em um **Data Warehouse Estrela**.

O modelo segue a abordagem **estrela (star schema)**, tendo **duas tabelas fato centrais** e **dimensões auxiliares** que funcionam como filtros e eixos de análise.

---

## 🎯 Objetivo

O modelo permite consultas analíticas sobre:

- **Horas trabalhadas** por projeto, programa, tarefa, funcionário e período
- **Custos acumulados** (mão de obra + materiais)
- **Consumo de materiais** por projeto
- **Pedidos de compra** e acompanhamento de entregas
- **Desempenho de fornecedores** e lead times
- **Evolução temporal** (burnup) de horas, custos e pedidos
- **Alertas de materiais críticos** com base em estoque e pedidos pendentes

Considerando diversas combinações de filtros — como **projeto**, **programa**, **tarefa**, **material**, **fornecedor**, **status do pedido** e **intervalo temporal**.

Este modelo permite a geração de dashboards dinâmicos e agregações eficientes, aproveitando índices estratégicos e consultas otimizadas.

---

## 🧮 Tabelas

### **1️⃣ Tabelas Fato**

#### **1.1 Fato_Projeto**

Contém os dados quantitativos e métricas de **horas trabalhadas** e **materiais empenhados**, registrando eventos atômicos.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | INTEGER | Identificador único do registro de fato |
| `data_referencia` | DATE | Data do evento (hora trabalhada ou empenho) |
| `projeto_id` | INTEGER | Chave estrangeira para `Dim_Projeto` |
| `programa_id` | INTEGER | Chave estrangeira para `Dim_Programa` |
| `tarefa_id` | INTEGER | Chave estrangeira para `Dim_Tarefa` (NULL para materiais) |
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

> 💡 **Diferencial:** A tabela fato armazena eventos atômicos, permitindo consultas de acumulação (burnup) e análises multidimensionais com alta performance.

---

#### **1.2 Fato_Compras**

Contém os dados quantitativos e métricas de **pedidos de compra e solicitações**, permitindo análise de lead times e desempenho de fornecedores.

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id` | INTEGER | Identificador único do registro de fato |
| `data_referencia` | DATE | Data do evento (solicitação ou pedido) |
| `solicitacao_origem_id` | INTEGER | ID original da solicitação (rastreabilidade) |
| `pedido_origem_id` | INTEGER | ID original do pedido (rastreabilidade) |
| `projeto_id` | INTEGER | Chave estrangeira para `Dim_Projeto` |
| `material_id` | INTEGER | Chave estrangeira para `Dim_Material` |
| `fornecedor_id` | INTEGER | Chave estrangeira para `Dim_Fornecedor` |
| `status_id` | INTEGER | Chave estrangeira para `Dim_Status_Pedido` |
| `tempo_id` | INTEGER | Chave estrangeira para `Dim_Tempo` |
| `quantidade_solicitada` | INTEGER | Quantidade solicitada na compra |
| `quantidade_entregue` | INTEGER | Quantidade efetivamente entregue |
| `valor_alocado` | DECIMAL(10,2) | Valor estimado alocado para o projeto |
| `valor_total` | DECIMAL(10,2) | Valor total do pedido |
| `lead_time` | INTEGER | Dias entre pedido e previsão de entrega |
| `data_previsao_entrega` | DATE | Previsão de entrega do pedido |

> 💡 **Diferencial:** A Fato_Compras permite calcular lead time por fornecedor e material, essencial para os alertas de materiais críticos.

---

### **2️⃣ Dimensões**

Cada **dimensão representa um filtro selecionável** nas análises do Data Warehouse.

| Dimensão | Chave | Filtro que representa |
|----------|-------|----------------------|
| `Dim_Projeto` | `projeto_id` | Projeto selecionado |
| `Dim_Programa` | `programa_id` | Programa selecionado (ex: MANSUP, MANSUP-ER, MAX 1.2 AC) |
| `Dim_Tarefa` | `tarefa_id` | Tarefa específica do projeto |
| `Dim_Material` | `material_id` | Material utilizado no projeto |
| `Dim_Fornecedor` | `fornecedor_id` | Fornecedor do material |
| `Dim_Tempo` | `tempo_id` | Intervalo temporal (dia, mês, trimestre, ano) |
| `Dim_Status_Pedido` | `status_id` | Status do pedido (Aberto, Entregue, Cancelado) |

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