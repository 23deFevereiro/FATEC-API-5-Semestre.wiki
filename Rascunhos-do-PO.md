## Épicos
- EP1. Configuração da arquitetura do sistema
- EP2. Importação inicial de dados (CSV → banco)
- EP3. Modelagem analítica e consultas
- EP4. Backend e API analítica
- EP5. Dashboard e visualização de dados
- EP6. Filtros e exploração analítica
- EP7. Infraestrutura, testes e documentação

## User Stories
Rank | Prioridade | User Story | Story Points | Sprint | Requisito do Cliente
-- | -- | -- | -- | -- | --
1 | 🔴 Alta | Como gestor de projeto, quero visualizar um gráfico de barras com horas trabalhadas por funcionário para entender a distribuição de esforço da equipe separados por projeto | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF07](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
2 | 🔴 Alta | Como gestor, quero visualizar informações de cada projeto através da aplicação de filtro | 3 | 1 | [RF02](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
3 | 🔴 Alta | Como gestor, quero visualizar a evolução de horas trabalhadas por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o progresso das atividades | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF08](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
4 | 🔴 Alta | Como gestor, quero visualizar a evolução de custos por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o crescimento dos gastos | 8 | 1 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF09](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
5 | 🔴 Alta | Como gestor, quero calcular o custo total por projeto com base nas compras realizadas para avaliar o impacto financeiro dos projetos | 3 | 1 | [RF02](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
6 | 🟡 Média | Como gestor, quero visualizar a evolução de horas trabalhadas por programa ao longo do tempo para acompanhar o esforço agregado em nível estratégico | 8 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
7 | 🟡 Média | Como gestor, quero visualizar a evolução de custos por programa ao longo do tempo para analisar o comportamento financeiro dos programas | 8 | 2 |[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
8 | 🟡 Média | Como gestor, quero filtrar um programa específico e visualizar indicadores resumidos como custo estimado, custo real e total de projetos do programa para entender rapidamente sua situação geral | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
9 | 🟡 Média | Como gestor, quero visualizar um gráfico de barras com horas trabalhadas por programa para comparar o esforço entre diferentes projetos | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
10 | 🟡 Média | Como gestor, quero visualizar a distribuição de status dos projetos de um programa em um gráfico de donut para entender rapidamente o andamento das iniciativas. | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
11 | 🟡 Média | Como gestor, quero navegar entre as visões de programa e projeto diretamente pelos dashboards para explorar os dados do nível estratégico ao operacional | 5 | 2 | [RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
12 | 🟡 Média | Como gestor, quero visualizar uma tabela de projetos com desvios de horas contendo informações como horas estimadas, horas realizadas, progresso das tarefas e desvio para identificar projetos que precisam de atenção. | 8 | 2 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
13 | 🟡 Média | Como gestor, quero visualizar o consumo de materiais por projeto ao longo do tempo para entender como os recursos físicos são utilizados nos projetos | 5 | 3 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
14 | 🔴 Alta | Como gestor, quero identificar materiais com estoque insuficiente para execução do projeto para antecipar a necessidade de novas compras | 8 | 3 | [RF02](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
15 | 🔴 Alta | Como gestor, quero visualizar a data limite para realizar uma requisição de compra com base no consumo previsto e no lead time do material para evitar atrasos nos projetos | 8 | 3 | [RF02](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
16 | 🟢 Baixa | Como gestor, quero exportar informações dos dashboards em formatos como CSV ou Excel para compartilhar análises com outras áreas da organização | 3 | 3 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF14](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)

## Technical Stories
Rank | Prioridade | Task Técnica | Story Points | Sprint
-- | -- | -- | -- | --
1 | 🔴 Alta | Configurar projeto backend com Django e estrutura inicial da aplicação | - | 1
2 | 🔴 Alta | Configurar projeto frontend com Vue3 e estrutura base do dashboard | - | 1
3 | 🔴 Alta | Configurar banco de dados PostgreSQL e conexão com o backend | - | 1
4 | 🔴 Alta | Criar estrutura inicial das tabelas no banco de dados para armazenar os dados dos CSV | - | 1
5 | 🔴 Alta | Implementar script de importação dos arquivos CSV para popular o banco de dados | - | 1
6 | 🟡 Média | Implementar tratamento e normalização de dados durante a importação (datas, valores, ids) | - | 1
22 | 🟢 Baixa | Documentar arquitetura do sistema e estrutura do banco de dados | - | 3
23 | 🟢 Baixa | Documentar endpoints da API e fluxo de dados do sistema | - | 3
24 | 🟢 Baixa | Realizar testes de integração entre banco, backend e frontend | - | 3
25 | 🟢 Baixa | Implementar melhorias e novos gráficos analíticos definidos para a Sprint 3 | - | 3

## Tudo junto (estou validando para ver se não perdi informação)
Épico | User Story | Prioridade
-- | -- | --
EP1 | US01 – Setup do backend - Como desenvolvedor quero configurar o backend com Django para centralizar o processamento e exposição dos dados analíticos | Alta
EP1 | US02 – Setup do frontend - Como desenvolvedor quero configurar o frontend com Vue3 para construir o dashboard analítico do sistema | Alta
EP1 | US03 – Configuração do banco de dados - Como desenvolvedor quero configurar o PostgreSQL para armazenar os dados consolidados do sistema | Alta
EP2 | US04 – Estruturar tabelas do banco - Como engenheiro de dados quero criar tabelas para as entidades para armazenar os dados provenientes dos CSV | Alta
EP2 | US05 – Implementar script de importação CSV - Como desenvolvedor quero criar um script para importar os CSV fornecidos pelo cliente para popular o banco de dados com os dados iniciais | Alta
EP2 | US06 – Tratar inconsistências de dados - Como sistema quero normalizar campos como datas, valores e identificadores para garantir consistência nas análises | Média
EP3 | US07 – Modelar relacionamentos entre entidades do banco de dados - Como engenheiro de dados quero relacionar entidades para permitir análises multidimensionais | Alta
EP3 | US08 – Criar consultas agregadas de horas trabalhadas - Como gestor de projeto quero calcular o total de horas trabalhadas por usuário e por projeto para acompanhar o esforço de desenvolvimento | Alta
EP3 | US09 – Criar consultas agregadas de custos - Como gestor financeiro quero calcular o custo total por projeto com base nas compras realizadas para avaliar o impacto financeiro dos projetos | Alta
EP3 | US10 – Criar consultas agregadas por programa - Como gestor quero consolidar horas e custos por programa para permitir análises em nível estratégico | Média
EP4 | US11 – API para horas por usuário - Como frontend quero acessar um endpoint com horas totais por usuário em cada projeto para exibir o gráfico de horas trabalhadas | Alta
EP4 | US12 – API para horas por projeto - Como frontend quero acessar dados agregados de horas por projeto para exibir gráficos comparativos entre projetos | Alta
EP4 | US13 – API para evolução temporal de horas - Como frontend quero consultar séries temporais de horas por projeto para gerar gráficos de evolução temporal | Média
EP4 | US14 – API para evolução temporal de custos - Como frontend quero consultar séries temporais de custo por projeto para gerar gráficos de evolução de gastos | Alta
EP4 | US15 – API para métricas por programa - Como frontend quero acessar dados agregados de horas e custos por programa para gerar análises estratégicas | Média
EP5 | US16 – Gráfico de barras de horas por usuário - Como gestor de projeto quero visualizar um gráfico de barras com horas trabalhadas por usuário para entender a distribuição de esforço da equipe | Alta
EP5 | US17 – Gráfico de barras de horas por projeto - Como gestor quero visualizar um gráfico de barras com horas trabalhadas por projeto para comparar esforço entre projetos | Alta
EP5 | US18 – Gráfico multi-linha de evolução de horas por projeto - Como gestor quero visualizar a evolução de horas trabalhadas por projeto ao longo do tempo | Alta
EP5 | US19 – Gráfico multi-linha de evolução de custos por projeto - Como gestor financeiro quero visualizar a evolução de custos por projeto ao longo do tempo | Alta
EP5 | US20 – Gráfico multi-linha de evolução de horas por programa - Como gestor quero visualizar a evolução de horas trabalhadas por programa ao longo do tempo | Média
EP5 | US21 – Gráfico multi-linha de evolução de custos por programa - Como gestor financeiro quero visualizar a evolução de custos por programa ao longo do tempo | Média
EP5 | US22 – Gráfico de barras de horas por programa - Como gestor quero visualizar um gráfico de barras com horas trabalhadas por programa | Média
EP5 | US23 – Gráfico de barras de horas por programa - Como gestor quero visualizar uma tela para navegação dos detalhes de programas, projetos e tarefas | Média
EP6 | US24 – Filtro por status de projeto - Como usuário do dashboard quero filtrar os gráficos pelo status do projeto para analisar diferentes cenários | Alta
EP6 | US25 – Atualização dinâmica dos gráficos - Como usuário quero que os gráficos sejam atualizados automaticamente ao aplicar filtros para explorar os dados de forma interativa | Média
EP7 | US26 – Documentação da arquitetura - Como equipe do projeto quero documentar arquitetura, modelo de dados e endpoints da API para facilitar manutenção e apresentação do sistema | Baixa
EP7 | US27 – Testes de integração do sistema - Como equipe quero validar ingestão, consultas e visualização dos dados para garantir funcionamento correto da solução | Baixa

## Sprints
### Sprint 1
Objetivo: importar dados e gerar primeiros gráficos
- Setup backend
- Setup frontend
- Setup banco
- Estrutura tabelas
- Importação CSV
- Modelagem inicial das relações
- API horas por usuário
- API horas por projeto
- Gráfico horas por usuário
- Gráfico horas por projeto

Entrega esperada:

- Dados carregados no banco
- API funcionando
- Gráfico de Barra — Horas trabalhadas total por usuário no projeto
- Gráfico de Barra — Horas por projeto
- Gáfico de Multi-linha — Projeto / tempo (com filtro de status)
- Gráfico de Multi-linha — Projeto / custo

### Sprint 2
- Tratamento e validação dos dados
- Consultas agregadas por programa
- APIs para métricas por programa
- Gráfico evolução de horas
- Gráfico evolução de custos

Entrega esperada:

- Gráfico de Multi-linha — Programa / tempo
- Gráfico de Multi-linha — Programa / custo
- Gráfico de Barra — Horas por programa (com filtro de status)

### Sprint 3
- Filtros por status
- Atualização dinâmica dos gráficos
- Testes
- Documentação

Entrega esperada:
- Gráfico: TODO
- Gráfico: TODO
- Gráfico: TODO
- Documentação final
- Validação do sistema
