![WhatsApp Image 2026-03-24 at 21 40 10](https://github.com/user-attachments/assets/a8e4093c-14fd-484a-89af-b10af3e9abc4)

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
1 | 🔴 Alta | Como gestor de projeto, quero visualizar um gráfico de barras com horas trabalhadas por funcionário para entender a distribuição de esforço da equipe separados por projeto | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF07](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
2 | 🔴 Alta | Como gestor, quero visualizar informações de cada projeto através da aplicação de filtro | 3 | 1 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
3 | 🔴 Alta | Como gestor, quero visualizar a evolução de horas trabalhadas por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o progresso das atividades | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF08](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
4 | 🔴 Alta | Como gestor, quero visualizar a evolução de custos por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o crescimento dos gastos | 8 | 1 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF09](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
5 | 🔴 Alta | Como gestor, quero calcular o custo total por projeto com base nas compras realizadas para avaliar o impacto financeiro dos projetos | 3 | 1 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
6 | 🟡 Média | Como gestor, quero visualizar a evolução de horas trabalhadas por programa ao longo do tempo para acompanhar o esforço agregado em nível estratégico | 8 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
7 | 🟡 Média | Como gestor, quero visualizar a evolução de custos por programa ao longo do tempo para analisar o comportamento financeiro dos programas | 8 | 2 |[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
8 | 🟡 Média | Como gestor, quero filtrar um programa específico e visualizar indicadores resumidos como custo estimado, custo real e total de projetos do programa para entender rapidamente sua situação geral | 5 | 2 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
9 | 🟡 Média | Como gestor, quero visualizar um gráfico de barras com horas trabalhadas por programa para comparar o esforço entre diferentes projetos | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
10 | 🟡 Média | Como gestor, quero visualizar a distribuição de status dos projetos de um programa em um gráfico de donut para entender rapidamente o andamento das iniciativas. | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
11 | 🟡 Média | Como gestor, quero navegar entre as visões de programa e projeto diretamente pelos dashboards para explorar os dados do nível estratégico ao operacional | 5 | 2 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF13](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
12 | 🟡 Média | Como gestor, quero visualizar uma tabela de projetos com desvios de horas contendo informações como horas estimadas, horas realizadas, progresso das tarefas e desvio para identificar projetos que precisam de atenção. | 8 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
13 | 🟡 Média | Como gestor, quero visualizar o consumo de materiais por projeto ao longo do tempo para entender como os recursos físicos são utilizados nos projetos | 5 | 3 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
14 | 🔴 Alta | Como gestor, quero identificar materiais com estoque insuficiente para execução do projeto para antecipar a necessidade de novas compras | 8 | 3 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
15 | 🔴 Alta | Como gestor, quero visualizar a data limite para realizar uma requisição de compra com base no consumo previsto e no lead time do material para evitar atrasos nos projetos | 8 | 3 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
16 | 🟢 Baixa | Como gestor, quero exportar informações dos dashboards em formatos como CSV ou Excel para compartilhar análises com outras áreas da organização | 3 | 3 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF13](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)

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

README antes da tradução:
<span id="23-de-fevereiro">
<img width="1800" height="526" alt="image" src="https://github.com/user-attachments/assets/9c2f315d-9621-4fed-be78-2aaac163f5b7" />

<p align="center">
    <a href="#introducao">Introducao</a> |
    <a href="#desafio">Desafio</a> |  
    <a href="#solucao">Solução</a> |   
    <a href="#backlog-do-produto">Backlog do Produto</a> |
    <a href="#cronograma-de-evolucao">Cronograma de Evolução do Projeto</a> |
    <a href="#cronograma-de-sprints">Cronograma de Sprints</a> |
    <a href="#tecnologias">Tecnologias</a> |
    <a href="#executar-usar-testar-o-projeto">Executar, Usar e Testar o Projeto</a> |
    <a href="#estrutura-do-projeto">Estrutura do Projeto</a> |
    <a href="#documentacao">Documentação</a> |
    <a href="#equipe">Equipe</a>
</p>

<span id="introducao">
    
## 📍 Introdução
Este projeto foi desenvolvido pelo grupo **23 de fevereiro**, composto por estudantes do 5º semestre de Tecnologia em Banco de Dados da Fatec São José dos Campos.

A proposta é criar a `Lunae`, uma ferramenta de extração, tratativa de dados e visão analítica, integrada às base de dados da empresa parceira **SIATT**, com foco em criar dashboards das informações que a empresa dispõe. A Lunae permitirá que gestores façam análises históricas e estratégicas e, assim, gerar indicadores relevantes para a gestão de programas e projetos.

### SIATT: A Empresa Cliente
O projeto é uma solução voltada à SIATT – **Sistemas Integrados de Alto Teor Tecnológico**, empresa brasileira fundada em 2015 e sediada no Parque Tecnológico de São José dos Campos (SP). Especializada no desenvolvimento e integração de sistemas de alta tecnologia para os setores de defesa e aeroespacial, a companhia atua na criação de soluções avançadas como mísseis e armamentos inteligentes, sistemas de guiagem e navegação, radares, aviônicos e sistemas de comunicação e controle. Com uma equipe majoritariamente formada por engenheiros e especialistas, a SIATT participa de projetos estratégicos para as Forças Armadas brasileiras, incluindo o desenvolvimento do MANSUP (Míssil Antinavio Nacional), além de colaborar em iniciativas tecnológicas voltadas à segurança, monitoramento e comunicação em ambientes complexos.

---

<span id="desafio">

## 🧩 Desafio

<details>
     
<summary>Clique aqui</summary>
<br>
A empresa desenvolve projetos estratégicos organizados em programas institucionais, envolvendo atividades de engenharia, aquisição de materiais e execução de tarefas técnicas especializadas.
<br>
<br>
Atualmente, as informações relacionadas a solicitações de compra, pedidos, empenho de materiais, controle de estoque, tarefas de desenvolvimento e horas trabalhadas encontram-se distribuídas em diferentes tabelas e sistemas, sem uma visão analítica consolidada.
<br>
<br>
A ausência de integração entre os dados dificulta a análise do custo real dos projetos, a comparação entre programas e o acompanhamento do consumo de materiais e horas técnicas ao longo do tempo. Gestores de projeto e responsáveis pelo acompanhamento financeiro enfrentam dificuldades para responder questões como: quanto cada projeto consumiu em materiais? Qual o custo total de horas técnicas? Qual é o custo real do produto considerando materiais e esforço de desenvolvimento?
<br>
<br>
O desafio consiste em projetar e implementar um ambiente analítico capaz de integrar informações provenientes das áreas de projetos, aquisições e desenvolvimento, estruturando os dados de forma adequada para apoiar análises históricas e estratégicas. A solução deverá permitir a exploração multidimensional das informações, possibilitando a geração de indicadores relevantes para a gestão de programas e projetos.
<br>
<br>
O detalhamento das regras de negócio, definição de métricas, critérios de consolidação e priorização das análises deverá ser construído pelos alunos em conjunto com o parceiro ao longo do projeto, por meio das interações realizadas via Slack, seguindo a abordagem incremental prevista na metodologia ágil adotada.

</details>

<span id="solucao">

## 🏅 Solução

<details>

<summary>Clique aqui</summary>
<br>
A Lunae é uma plataforma analítica que integra dados de tarefas, projetos, programas, compras e horas trabalhadas, consolidando informações que atualmente estão dispersas em diferentes sistemas e tabelas. Por meio da importação de arquivos CSV fornecidos pelo parceiro, os dados são processados, tratados e armazenados em um banco de dados estruturado, permitindo consultas analíticas precisas.
<br>
<br>
A solução fornece um dashboard interativo com gráficos de barras e linhas que permitem aos gestores acompanhar o consumo de recursos, evolução de custos e esforço técnico por projeto e programa, além de aplicar filtros para explorar diferentes cenários. Com isso, a Lunae oferece uma visão consolidada e multidimensional, apoiando a tomada de decisão e a gestão estratégica dos programas institucionais da empresa.

</details>

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="backlog-do-produto">

## 📋 Backlog do Produto

Rank | Prioridade | User Story | Story Points | Sprint | Requisito do Cliente
-- | -- | -- | -- | -- | --
1 | 🔴 Alta | Como gestor de projeto, quero visualizar um gráfico de barras com horas trabalhadas por funcionário para entender a distribuição de esforço da equipe separados por projeto | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF07](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
2 | 🔴 Alta | Como gestor, quero filtrar um projeto específico e visualizar indicadores resumidos como custo total e tempo total para entender rapidamente sua situação geral | 3 | 1 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
3 | 🔴 Alta | Como gestor, quero visualizar a evolução de horas trabalhadas por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o progresso das atividades | 8 | 1 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF08](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
4 | 🔴 Alta | Como gestor, quero visualizar a evolução de custos por projeto ao longo do tempo em um gráfico multi-linha para acompanhar o crescimento dos gastos | 8 | 1 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF09](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
5 | 🔴 Alta | Como gestor, quero visualizar o custo investida em cada material através de uma tabela de materiais para avaliar o impacto financeiro dos projetos | 3 | 1 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
6 | 🟡 Média | Como gestor, quero visualizar a evolução de horas trabalhadas por programa ao longo do tempo para acompanhar o esforço agregado em nível estratégico | 8 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
7 | 🟡 Média | Como gestor, quero visualizar a evolução de custos por programa ao longo do tempo para analisar o comportamento financeiro dos programas | 8 | 2 |[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
8 | 🟡 Média | Como gestor, quero filtrar um programa específico e visualizar indicadores resumidos como custo estimado, custo real, horas estimadas, horas reais e total de projetos do programa para entender rapidamente sua situação geral | 5 | 2 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
9 | 🟡 Média | Como gestor, quero visualizar um gráfico de barras com horas trabalhadas por programa para comparar o esforço entre diferentes projetos | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
10 | 🟡 Média | Como gestor, quero visualizar a distribuição de status dos projetos de um programa em um gráfico de donut para entender rapidamente o andamento das iniciativas. | 5 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF10](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
11 | 🟡 Média | Como gestor, quero navegar entre as visões de programa e projeto diretamente pelos dashboards para explorar os dados do nível estratégico ao operacional | 5 | 2 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF13](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
12 | 🟡 Média | Como gestor, quero visualizar uma tabela de projetos com desvios de horas contendo informações como horas estimadas, horas realizadas, progresso das tarefas e desvio para identificar projetos que precisam de atenção. | 8 | 2 | [RF05](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF12](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
13 | 🟡 Média | Como gestor, quero visualizar o consumo de materiais por projeto ao longo do tempo em forma de gráfico de depleção para entender como os recursos físicos são utilizados nos projetos | 5 | 3 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
14 | 🔴 Alta | Como gestor, quero identificar materiais com estoque insuficiente através de cards de alerta com os materiais mais críticos para execução do projeto para antecipar a necessidade de novas compras | 8 | 3 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
15 | 🔴 Alta | Como gestor, quero visualizar a data limite para realizar uma requisição de compra com base no consumo previsto e no lead time do material para evitar atrasos nos projetos | 8 | 3 | [RF06](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)
16 | 🟢 Baixa | Como gestor, quero exportar informações dos dashboards em formatos como CSV ou Excel para compartilhar análises com outras áreas da organização | 3 | 3 | [RF11](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)/[RF13](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/3.-Documenta%C3%A7%C3%A3o-de-Produto#requisitos-funcionais)

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="cronograma-de-evolucao">
    
## ⏱️ Cronograma de Evolução do Projeto

| Etapa            | Kick-Off | Sprint 1 | Sprint 2 | Sprint 3 |
| ---------------- | -------- | -------- | -------- | -------- |
| Planejamento     | ████████ | ████████ | ████     |          |
| Modelagem do DW  | ████████ | ██       |          |          |
| Backend (Django) |          | ████████ | ████████ | ████████ |
| Frontend (Vue)   |          | ████████ | ████████ | ████████ |
| Dashboards       |          | ████████ | ████████ | ████████ |
| Testes           |          | ████████ | ████████ | ████████ |

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="cronograma-de-sprints">
    
## 📅 Cronograma de Sprints

| Sprint | Início | Fim | Histórico | Entrega |
|-|-|-|-|-|
| Kick off | 02/03/2026 | 15/03/2026 | --- | --- |
| SPRINT 1 | 16/03/2026 | 05/04/2026 | [Sprint 1 Docs](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/5.-Documenta%C3%A7%C3%A3o-das-Sprints#sprint-1) | [Vídeo - TODO]() |
| SPRINT 2 | 13/04/2026 | 03/05/2026 | [Sprint 2 Docs](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/5.-Documenta%C3%A7%C3%A3o-das-Sprints#sprint-2) | [Vídeo - TODO]() |
| SPRINT 3 | 11/05/2026 | 31/05/2026 | [Sprint 3 Docs](https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki/5.-Documenta%C3%A7%C3%A3o-das-Sprints#sprint-3) | [Vídeo - TODO]() |
| Feira de Soluções | 11/06/2026 | --- | --- | --- |

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="tecnologias">

## 💻 Tecnologias

<p align="center">
  <img src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D" />
  <img src="https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" />
  <img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-CED4DA?style=for-the-badge&logo=visual-studio-code&logoColor=0078D4" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" />
</p>

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="estrutura-do-projeto">
    
## 🗂️ Estrutura do Projeto

TODO

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="executar-usar-testar-o-projeto">
    
## 🚀 Executar, Usar e Testar o Projeto

TODO

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="documentacao">

## 📚 Documentação

<a href="https://www.figma.com/design/UGtbRBRk3JZqQ7Vx9TMAQ8/API-5-Sem?node-id=0-1&p=f&t=2RMKV3keLHuhPPgL-0">Wireframe</a>

<a href="https://github.com/23deFevereiro/FATEC-API-5-Semestre/wiki">Documentação</a>

→ <a href="#23-de-fevereiro">Voltar ao topo</a>

---

<span id="equipe">

## :busts_in_silhouette: Equipe

<div align="center">

| Nome | Função | Networking | Identificação |
|---|---|---|---|
| Augusto Piatto | Product Owner | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/augusto-piatto/) [![GitHub](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/augustopiatto) | <img src="https://media.licdn.com/dms/image/v2/D4D03AQHIufwtUAtP-g/profile-displayphoto-shrink_800_800/B4DZTbun62HAAg-/0/1738853220594?e=1774483200&v=beta&t=3HthESSDspBYXny1gmIWKqkbhdxXaLLZe_UnTdCidng" width="60"> |
| Davi Soares | Scrum Master | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/dsf21/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/DaviSFS21) | <img src="https://media.licdn.com/dms/image/v2/D5603AQH4Mq-L9oCcvQ/profile-displayphoto-crop_800_800/B56ZlN660SIsAI-/0/1757948918646?e=1774483200&v=beta&t=LtvBfkP3zSOK9FI9lFlSDA6BNhOMU4pn0wfoAXT0taw" width="60"> |
| João Paulista | Dev Team | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/joaopaulista/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/joaopaulista) | <img src="https://media.licdn.com/dms/image/v2/D4E03AQHC8f40eim1BA/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1727891030117?e=1774483200&v=beta&t=lUqkcfaiVL7nnI_lQQv-LacAhXSHAnGYpSZAuWyGMvc" width="60"> |
| João Ventura | Dev Team | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/joão-pedro-ventura-51988a21b/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/jauventur) | <img src="https://media.licdn.com/dms/image/v2/D4D03AQEyWGUnjpFoXw/profile-displayphoto-shrink_800_800/B4DZVYUR3sG4Ac-/0/1740943467142?e=1774483200&v=beta&t=C8fTzvieLo4sY47TwCb5v3i1Kt8jgn9WUKYdP2vfyBM" width="60"> |
| Matheus Marciano | Dev Team | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/matheus-marciano-leite/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/marcyleite) | <img src="https://media.licdn.com/dms/image/v2/D4D03AQGpkZizsf7guQ/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1697472746080?e=1774483200&v=beta&t=fE97NHSmwVgyuFCQ8Ww81XJ7eXD4wLcttk3PWcW4CoM" width="60"> |
| Tiago Alberto | Dev Team | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/tiago-alberto-303909167/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/Tiago17santos) | <img src="https://media.licdn.com/dms/image/v2/D4D03AQGueuuOSlgVKA/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1719004996407?e=1774483200&v=beta&t=58jo0Tm7oeStLml2Ww5upJGJc7suChq6QjrFphHjabw" width="60"> |
| Tiago Torres | Dev Team | [![Linkedin](https://img.shields.io/badge/Linkedin-blue?logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/tiago-torres-dos-reis/) [![Github](https://img.shields.io/badge/GitHub-111217?logo=github&logoColor=white)](https://github.com/TiagoTReis) | <img src="https://media.licdn.com/dms/image/v2/D4D35AQHO-0RsXZghfw/profile-framedphoto-shrink_800_800/profile-framedphoto-shrink_800_800/0/1737581648985?e=1773601200&v=beta&t=Ho2cWDEntTd8jQ1kWM9KX4ioJSCADEat7pCHhtE6JLc" width="60"> |

</div>

→ <a href="#23-de-fevereiro">Voltar ao topo</a>


