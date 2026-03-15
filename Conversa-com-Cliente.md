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
