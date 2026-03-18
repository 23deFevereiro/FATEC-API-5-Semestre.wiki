# Conversa com Cliente

Histórico de perguntas e respostas, para que todos os membros da equipe tenham visibilidade do histórico

---

### 1. Os dados vão ser atualizados nas bases existentes? Ou posso considerar que só vamos tratar com dados históricos?

Resposta: Vamos tratar apenas os dados existentes, a aplicação não precisa atualizar os dados.

---

### 2. Caso os dados forem sendo atualizados/criados com o tempo, existirão novos campos na base que vão exigir uma nova tratativa para inserção no banco unificado?

Resposta: Os dados não serão atualizados, assim não se preocupe com campos extras no banco (por parte dos dados que enviamos no csv).

---

### 3. No documento existem exemplos de métricas que seriam interessantes para os gestores. Devemos seguir nesse caminho ou existe algum insight diferente que você deseje? E essas informações devem estar disponíveis visualmente de alguma maneira específica?

Resposta: Verifique o arquivo que foi disponibilizado na apresentação e veja se por ventura responde esta sua questão em relação as métricas. Foi enviado as tabelas, acredito que com elas em mãos fica mais claro cruzar estas informações para conseguir exibir em dashboards. Fica a critério do grupo decidir como extrair melhor as informações destes dados.

---

### 4. Qual a expectativa de uso do produto? Quantas pessoas por hora, dia e mês? Horários de pico são previstos/conhecidos?

Resposta: este sistema é utilizado a principio apenas para a gerência, não precisa se preocupar com escalabilidade neste momento do processo.

Resposta2 (correção do cliente):
Volumes esperados:
- On‑prem Microsoft: ~100 (mês1) → concorrência estimada ~5–10 simultâneos; ~2.000 (mês12) → ~20–50; ~10.000 (mês18) → ~200.
- Linux / Cloud: ~200 (mês1) → ~10–20 simultâneos; ~4.000 (mês12) → ~40–100; ~20.000 (mês18) → ~400.
- Picos: ocorrências dentro do expediente (8h‑dia); nenhum pico extraordinário previsto hoje.

Sugiro confirmar os requisitos com seu professor de DEVOPs para q  a escalabilidade atenda os requisitos da disciplina

---

### 5. Qual a quantidade de horas que cada funcionario trabalha por dia? E qual escala? 5x2?

Resposta: Jornada 8h/dia regime 5x2

### 6. Vimos que temos dados discrepantes, como na tabela "tempo_tarefas" o eng. 1 é responsável pela tarefa_id 86, mas ao olhar "tarefas_projeto", a tarefa de id 86 está associada ao eng. 3. As discrepâncias são esperadas ou foi um erro da base de dados? Como devemos fazer a tratativa desses casos?

---

Resposta: Foi um erro da base de dados, pode associar a tarefa 86 ao eng. 3.... Caso haja outros conflitos, leve sempre em consideração os dados presente em tarefas_projeto.

### 7. Vocês tem alguma estrutura pronta para fazermos deploy do banco em nuvem?

Resposta: Por sermos uma empresa de defesa, nossos dados sensíveis não são hospedados em nuvem pública; toda a infraestrutura de produção e os deploys são feitos em servidores internos e acessíveis apenas via intranet.

---

### 8. A proposta de MVP está muito boa, estes gráficos cobrem bem a pergunta descrita no slide.

Resposta: Sugestões: adicione mais alguns filtros como por exemplo periodo, projeto, fornecedor...

---

### 9. Sobre banco, devemos usar algum específico?

Resposta: Quanto a utilizar algum banco específico, fica a critério da equipe. Na SIATT usamos MySQL/MariaDB, mas não é requisito obrigatório. Sugiro utilizarem o SGBD com o qual estiverem mais familiarizados

---

### 10. Boa noite, Thiago, ainda não consegui validar com o professor a parte de escalabilidade, assim que conseguir, dou um retorno. Mas vou deixar o mais alinhado possível com as informações que você me passou.

Queria trazer pra você um pouco mais da ideia do que tivemos para a primeira Sprint, para ter certeza que estamos alinhados. O Figma com o wireframe navegável é este:
https://www.figma.com/proto/UGtbRBRk3JZqQ7Vx9TMAQ8/API-5-Sem?node-id=0-1&t=xlVaQj9UlVCwPiNW-1
Quero deixar claro que por enquanto só pretendemos entregar a view de "Projeto" na primeira Sprint, com os seguintes gráficos, conforme alinhamos:
- Multi-linha horas x tempo. Cada linha representa um projeto, e assim é possível ver a evolução de cada um;
- Multi-linha custo x tempo. Cada linha representa um projeto, e assim também é possível ver a evolução sob a perspectiva de gastos;
- Barra horas x funcionários. Assim é possível facilitar a comparação de tempo dedicado por projeto de cada funcionário e, verificar o total de horas gastas no projeto.
    - Um ponto sobre este gráfico. Havíamos combinado um gráfico de horas total gastas para cada projeto, mas com uma visualização por projeto esse gráfico perde o sentido. É interessante colocar a soma do total de horas gastas no projeto como uma informação separada?

Adicionamos uma informação de custo total do projeto pois é uma informação importante para os gestores verem.

Dúvidas:
1. Pensamos em adicionar duas tabelas para a view de "Projeto", uma de materiais que exibe o custo e quantidade que será gasto com cada material no projeto, baseado em estoque, empenho e solicitações de compra; E uma tabela exibindo os funcionários que irão atuar no projeto, exibindo as horas atuadas até o momento e quais os outros projetos que o funcionário está atuando. Essa entrega tem valor para vocês?
2. Estamos pensando na parte de filtros como foi sugerida por você. Após pensar nesta entrega da Sprint 1 estimamos que a capacidade do time está alinhada para as entregas acima. Podemos conversar sobre a entrega da parte de filtros para a Sprint 2?
3. Para a Sprint 2, pensamos em trabalhar em uma view em cima de "Programa" para ter uma visão macro, você acredita que faz sentido para nossa entrega? Ou acha melhor ter uma visão micro, com uma view de "Tarefa"?
4. Para a Sprint 3, pensamos em exibir informações que auxiliem o time a prever a necessidade de materiais, contando o lead time de entrega, de forma que o prazo dos projetos consigam ser atendidos. Essa entrega tem valor para vocês?
5. Ainda na Sprint 3, pensamos também se seria interessante para os gestores poderem exportar informações dos gráficos e tabelas em algum formato específico, para que possam compartilhar com as áreas. Essa entrega tem valor para vocês?

Resposta: A

---

### 11. E percebemos outras inconsitências nos dados, pode nos orientar como tratá-las?
1. Diferença de fornecedores entre tabelas - Os nomes dos fornecedores em "solicitacao_compra "não coincidem com os da tabela "fornecedores".
Observação: todos os registros do CSV fornecedores foram criados em 04/03/2026, enquanto os registros de solicitacoes_compra possuem datas anteriores a 03/03/2026.
2. Status de projetos inconsistentes - Alguns projetos já encerrados possuem tarefas ou registros em status "Planejamento", "Em desenvolvimento" ou "Em testes". Ex: Projeto de id 6 em "projetos_programas" está "Concluído", mas em "tarefas_projeto" a tarefa de id 87, correspondente ao projeto de id 6, está em backlog.
3. Status de tarefas inconsistentes - Algumas tarefas em backlog já possuem horas trabalhadas registradas. Ex: Tarefa de id 12 em "tarefas_projeto" está em backlog; ao olhar em "tempo_tarefas" tem 3.55 horas.

Resposta: A

---

12. Obrigado, Thiago.
Queria saber um pouco mais sobre a infra agora. Estamos definindo algumas questões sobre o deploy da aplicação, e precisamos dessas respostas para definir nossa arquitetura:

1) Qual é o sistema operacional que será disponibilizado? Quais são os recursos que teremos em mãos? E se tratando da carga mencionada, o melhor cenário é termos uma máquina para o banco de dados e outra para a aplicação?
2) Docker está disponível para executar a aplicação?
3) Os servidores têm acesso à internet, ou são completamente isolados da rede externa?

Resposta: A

---
