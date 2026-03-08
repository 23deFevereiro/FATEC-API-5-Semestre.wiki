# Introdução
Esse projeto utiliza o github actions como orquestrador de tarefa para executar as tarefas envolvidas com CI, tanto no [repositorio pai](https://github.com/23deFevereiro/FATEC-API-5-Semestre) quanto nos submodules [Backend](https://github.com/23deFevereiro/API_5_SEM_BACK), [Frontend](https://github.com/23deFevereiro/API_5_SEM_FRONT).

## Workflows
### ci
Workflow responsavel por garantir a integridade e confiabilidade do codigo fonte. Esse workflow roda durante PRs e merges nas branch main e dev. O PR só pode ser aprovado depois de passar pelo CI. Esse workflow executa:
- [SonarQube](https://www.sonarsource.com/products/sonarqube/) checks para qualidade de código (lint) e cobertura de teste;
- [A definir (vitest? Não acredito que teste de front seja necessario | jest ou mocha?] Execução de testes unitarios e integrado dos repositórios;
- Testa a build do projeto.

### merge-release
Roda após a executação do `ci` no PR da dev para a main. Usa [semantic-release](https://semantic-release.gitbook.io/semantic-release/usage/installation) para analizar os commits (formato [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/)) para definir a nova versão (formato [Semantic Versioning](https://semver.org/)) e gerar o changelog. As tarefas desse worflow são:
- Roda semantic release e define changelog e nova versão;
- Atualiza o arquivo changelog.md e package.json com a nova versão do projeto;

### release
O workflow `release` é executado após o `ci` no merge com a main. Seu trabalho é:
- Criar a tag de versão no commit head;
- Criar uma release GitHub nessa tag com a descrição sendo o changelog;
- Executa estratégia de deploy [A definir, possivelmente criar uma imagem docker];
- Atualiza o parent para o novo commit head.