Esse documento descreve como iniciar o ambiente de desenvolvimento em sua máquina. É possível fazer isso localmente, utilizando os aplicativos instalados na máquina, ou usando o recurso **Dev Container** do VSCode (altamente recomendado).

## Dev Container

### Requisitos
- Docker

Com o Docker instalado, basta clicar no botão de **Remote Connection** no VSCode e selecionar `Reopen in Container`.  

Isso criará um ambiente isolado e padronizado com **Python**, **Node.js** e conexão com o **PostgreSQL** já configurados.

## Localmente

### Requisitos
- PostgreSQL
- Node.js
- Python 3

### Passos

É necessário configurar o arquivo `.env` similar ao `.env.example` na raiz do repositório.

Para instalar as dependências, execute: `npm i` na raiz do projeto e, em seguida: `npm run install:both`


## Execução
Independendo da forma em que esteja preparando o ambiente, para rodar os projetos basta executar: `npm run serve:both` na raiz do projeto. Isso iniciará **frontend e backend** simultaneamente.

Caso queira executar os projetos separadamente:

Backend: `python manage.py runserver 0.0.0.0:8000`

Frontend: `npm run dev`

