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

---

### 6. Vimos que temos dados discrepantes, como na tabela "tempo_tarefas" o eng. 1 é responsável pela tarefa_id 86, mas ao olhar "tarefas_projeto", a tarefa de id 86 está associada ao eng. 3. As discrepâncias são esperadas ou foi um erro da base de dados? Como devemos fazer a tratativa desses casos?

Resposta: Foi um erro da base de dados, pode associar a tarefa 86 ao eng. 3.... Caso haja outros conflitos, leve sempre em consideração os dados presente em tarefas_projeto.

---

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

Resposta: Boa tarde, Augusto. Analisamos o wireframe e a proposta de Sprints, ficou muito bom o trabalho do time. Seguem as respostas:

Sobre o wireframe da Sprint 1 (View de Projetos):
A estrutura está excelente. Os dois gráficos multi-linha (horas x tempo e custo x tempo) e o gráfico de barras (horas x funcionários) cobrem bem a necessidade analítica do gestor de projeto. O card de "Custo total do projeto" é uma informação essencial, boa adição.

Sobre a dúvida do gráfico de horas totais por projeto — sim, faz sentido colocar a soma total de horas gastas no projeto como um KPI separado (um card, similar ao custo total). Assim o gestor bate o olho e já tem as duas informações‑chave: custo total e horas totais.

Respostas às dúvidas:

1. Sim, as duas tabelas têm valor. A tabela de materiais (nome, custo, quantidade) ajuda o gestor a entender a composição de custo do projeto. A tabela de funcionários mostrando horas atuadas e projetos que participa é muito útil para gestão de alocação — o gestor precisa saber se um colaborador está sobrecarregado ou subutilizado. Podem entregar se a capacidade do time permitir.

2. Sem problemas, filtros ficam para a Sprint 2. Na Sprint 1 foquem na entrega dos dashboards funcionais com os dados corretos. O dropdown de seleção de projeto que vocês já colocaram no wireframe já é um bom começo. Na Sprint 2, expandam com filtros de período, status, fornecedor etc.

3. A view de "Programa" (visão macro) para a Sprint 2 faz bastante sentido. Inclusive, vimos no wireframe que vocês pensaram em KPIs excelentes: custo estimado vs custo real, total de projetos, tabela de "Projetos com Desvios de Hora" com indicadores de ação (semáforo) e o donut de status. Essa comparação estimado x real e o acompanhamento de desvio de horas são informações que a gerência de programa usa no dia a dia. Está muito alinhado com a nossa necessidade.

4. Sim, essa entrega da Sprint 3 tem muito valor. A tela de "Planejamento" com alertas de materiais críticos (< 30 dias), materiais em atenção, data de próxima compra recomendada e a tabela de risco de falta (estoque atual, consumo previsto, dias até acabar, data limite de compra) é exatamente o tipo de visão que precisamos para antecipar problemas de suprimento. A curva de depleção de estoque no gráfico também é muito útil — mostra visualmente quando o material vai atingir o ponto crítico. Excelente proposta.

5. Sim, exportação (CSV ou PDF) tem valor. Os gestores compartilham relatórios com outras áreas e diretoria. Pode ficar como entrega complementar na Sprint 3, sem comprometer as entregas principais.

No geral, o roadmap de 3 sprints está muito bem estruturado:
- Sprint 1: visão de Projeto (operacional)
- Sprint 2: visão de Programa (tático) + filtros
- Sprint 3: planejamento de materiais (preditivo) + exportação

Parabéns ao time pela proposta.

---

### 11. Boa noite, Thiago. Recebemos o novo excel que você enviou, mas ainda vimos algumas inconsistências. Conversei com a professora Juliana (P2) e alinhamos que a princípio vamos seguir com algumas soluções que o time pensou, pois está travando nossas tarefas. Caso precise que a gente resolva utilizando outra regra, favor nos informar.

1. Conflito de responsáveis por tarefas
Na tabela "tempo_tarefas", o engenheiro 1 está registrado como responsável pela tarefa_id 86, mas na tabela "tarefas_projeto "essa mesma tarefa está associada ao engenheiro 3.
 Solução que o cliente passou: Regra inicial: sempre considerar os dados presentes em "tarefas_projeto" como fonte de verdade.
2. Status de programas inconsistentes - Alguns programas já encerrados possuem projetos e tarefas em status "Planejamento", "Em desenvolvimento" ou "Em testes".
 Solução que o time pensou: Considerar os dados ""macro" como corretos, então, neste caso, "Programa" está concluído, logo, "Projeto" e "Tarefa" também deve estar
3. Status de projetos inconsistentes - Alguns projetos já encerrados possuem tarefas ou registros em status "Planejamento", "Em desenvolvimento" ou "Em testes". Ex: Projeto de id 6 em "projetos_programas" está "Concluído", mas em "tarefas_projeto" a tarefa de id 87, correspondente ao projeto de id 6, está em backlog.
 Solução que o time pensou: Considerar os dados ""macro" como corretos, então, neste caso, "Projeto" está concluído, logo, "Tarefa" também deve estar
4. Status de tarefas inconsistentes - Algumas tarefas em backlog já possuem horas trabalhadas registradas. Ex: Tarefa de id 12 em "tarefas_projeto" está em backlog; ao olhar em "tempo_tarefas" tem 3.55 horas.
 Solução que o time pensou: Considerar os dados de "horas" como corretos, pois é um campo mais difícil do funcionário preencher, então, por estar preenchido, deve estar correto e a "Tarefa" está em andamento ou concluída

Resposta: sobre as inconsistências e soluções que o time definiu com a professora Juliana:

1. Conflito de responsáveis por tarefas:
Confirmo. A regra segue: "tarefas_projeto" é sempre a fonte de verdade para atribuição de responsável. O que fizemos na correção dos dados (csv_fatec) já ajustou alguns casos, mas se encontrarem outros, mantenham essa mesma regra.

2. Status de programas inconsistentes (cascata macro → micro):
Concordamos com a solução do time. Se o Programa está "Concluído", forcem no ETL que os Projetos e Tarefas vinculados também sejam tratados como concluídos. Apliquem a regra de cascata: Programa → Projeto → Tarefa.

3. Status de projetos inconsistentes (mesma cascata):
Mesma lógica, concordamos. Se o Projeto está "Concluído", as Tarefas vinculadas devem ser tratadas como concluídas. Exemplo do projeto id 6: se o projeto está "Concluído", a tarefa 87 em backlog deve ser normalizada para concluída no ETL.

4. Status de tarefas em backlog com horas registradas:
Concordamos com a abordagem. Se existe registro de horas em "tempo_tarefas", a tarefa foi trabalhada. Sugestão de regra para o ETL:
- Se a tarefa tem horas registradas e a data_fim_prevista já passou → tratar como "Concluída"
- Se a tarefa tem horas registradas mas a data_fim_prevista ainda não chegou → tratar como "Em andamento"
Mas fica a critério do time definir a granularidade dessa lógica.

Sobre a inconsistência de fornecedores (item 1 do bloco anterior):
Na versão atualizada (csv_fatec), a tabela "solicitacoes_compra" não possui mais a coluna de fornecedor diretamente — o vínculo com fornecedor agora é feito através de "pedidos_compra" (campo fornecedor_id). Isso já resolve a inconsistência de nomes que vocês haviam identificado na versão anterior. Se ainda encontrarem algum fornecedor_id em "pedidos_compra" que não existe em "fornecedores", reportem para corrigirmos.

No mais, sigam com as soluções que definiram com a professora. Se surgirem novas inconsistências, tragam aqui que resolvemos.

---

### 12. Obrigado, Thiago.
Queria saber um pouco mais sobre a infra agora. Estamos definindo algumas questões sobre o deploy da aplicação, e precisamos dessas respostas para definir nossa arquitetura:

1) Qual é o sistema operacional que será disponibilizado? Quais são os recursos que teremos em mãos? E se tratando da carga mencionada, o melhor cenário é termos uma máquina para o banco de dados e outra para a aplicação?
2) Docker está disponível para executar a aplicação?
3) Os servidores têm acesso à internet, ou são completamente isolados da rede externa?

Resposta: Aguardando

---

### 13. Boa noite, Thiago. Um dos meus desenvolvedores terminou de identificar inconsistências, mas queria validar se o item 3 e 4 realmente são inconsistências.
O item 2 acredito que faça sentido a correção sem precisar validar com você, e os demais itens nós já havíamos validado. Acho que este relatório fica mais claro os pontos tratados

[pdf](https://drive.google.com/file/d/18R-XiIxbm0eM0ckbkGn1HJfxTahYxbk7/view?usp=drive_link)

Resposta: Aguardando

---

### 14. Também estou elaborando o cálculo dos materiais críticos, mas vi que posso ter tido uma interpretação errada dos dados. Pode me confirmar se entendi certo para validar se é realmente possível identificar os materiais críticos?
1. O "empenho" dos materiais seria a quantidade usada do material desde o início do projeto, certo?
2. A quantidade de materiais em estoque não precisa ser subtraída da quantidade do que foi "empenhada", certo? Se na tabela fornecida eu tenho 100 materiais de id "1" em estoque e 50 desse mesmo material "empenhado", não significa que tenho 50 em estoque, correto? Significa que o total é 150 (100 em estoque e 50 utilizados). Tive o entendimento correto?

Resposta: Aguardando

---

### 15. E precisava validar qual seria uma faixa aceitável para cada nível de "ação" nessa tabela, da sprint 2.
Considerei um cálculo de "desvio" como sendo  |(horas_realizadas - horas_estimadas) / horas_estimadas| × 100
A princípio pensei em "Manter funcionamento" para um desvio menor ou igual a 5%, "Monitorar" para desvio entre 5% e 15%, e "Revisar urgentemente o projeto para desvios acima de 15%.
O que acha?

Resposta: Aguardando

---

### 16. Mais um ponto para validação:
Para o gráfico de depleção de material da view de "Planejamento", eu reparei que os dados possuem apenas um registro de empenho, dessa forma o gráfico ficaria uma linha horizontal, com uma única queda. Pensei em fazer um cálculo de "consumo diário", baseado no "empenho_materiais" / (data_empenho do "empenho_materiais" - data_inicio do "projetos" e dessa forma o gráfico fica visualmente melhor. O que acha?

Resposta: Aguardando

---