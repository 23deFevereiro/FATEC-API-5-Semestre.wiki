# Introdução
Este projeto utiliza **GitHub Actions** como orquestrador de tarefas para executar os processos de **Integração Contínua (CI)**. Esses processos são aplicados tanto no [repositório principal](https://github.com/23deFevereiro/FATEC-API-5-Semestre) quanto nos submódulos [Backend](https://github.com/23deFevereiro/API_5_SEM_BACK) e [Frontend](https://github.com/23deFevereiro/API_5_SEM_FRONT).

## Workflows

### CI
Workflow responsável por garantir a **integridade e a confiabilidade do código-fonte**. Esse workflow é executado durante **Pull Requests** e **merges** nas branches `main` e `dev`.

Um PR só pode ser aprovado após a execução bem-sucedida do CI.

Esse workflow executa as seguintes tarefas:

- Execução de verificações do [SonarQube](https://www.sonarsource.com/products/sonarqube/) para análise de qualidade de código (lint) e cobertura de testes;
- Execução de testes unitários e integrados dos repositórios *(framework a definir — Vitest, Jest ou Mocha)*;
- Validação da build do projeto.

### merge-release
Executado após a conclusão do `ci` em Pull Requests da branch `dev` para `main`.

Esse workflow utiliza o [semantic-release](https://semantic-release.gitbook.io/semantic-release/usage/installation) para analisar os commits (seguindo o padrão [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)) e determinar automaticamente a nova versão do projeto, seguindo o padrão [Semantic Versioning](https://semver.org/).

Além disso, ele gera e atualiza o **changelog** do projeto.

As tarefas executadas são:

- Execução do **semantic-release** para determinar a nova versão e gerar o changelog;
- Atualização dos arquivos `CHANGELOG.md` e `package.json` com a nova versão do projeto.

### release
O workflow `release` é executado após a conclusão do `ci` em merges para a branch `main`.

Suas responsabilidades são:

- Criar a **tag de versão** no commit atual (`HEAD`);
- Criar uma **GitHub Release** associada à tag, utilizando o changelog como descrição;
- Executar a estratégia de **deploy** *(a definir — possivelmente criação de uma imagem Docker)*;
- Atualizar o repositório pai para apontar para o novo commit `HEAD`.