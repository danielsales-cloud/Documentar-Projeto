# Documentar-Projeto
Esse código implementa um servidor web simples de tarefas no estilo Kanban (com colunas "To-Do", "Doing" e "Done"), utilizando apenas Java puro (sem frameworks externos). Ao iniciar, ele carrega tarefas salvas de um arquivo CSV e disponibiliza uma interface web para criar, listar, mover e excluir tarefas.

Quando o programa é iniciado, ele configura um servidor HTTP na porta 8080. O caminho / serve uma página HTML que funciona como a interface do usuário. Já o caminho /api/tasks e seus derivados tratam requisições da API (GET, POST, PATCH e DELETE) para manipular as tarefas.

As tarefas são armazenadas em arrays (com capacidade máxima de 5000 itens), e cada tarefa tem um ID único, título, descrição, status (0 = To-Do, 1 = Doing, 2 = Done) e data de criação. As informações são lidas e salvas no arquivo data_tasks.csv.

No frontend (HTML + JavaScript), o usuário pode adicionar novas tarefas, ver as existentes, movê-las entre colunas ou excluí-las. As interações com a API são feitas via fetch, e os dados são atualizados dinamicamente na interface.

A parte de backend (Java) cuida do armazenamento, leitura e formatação dos dados em JSON, além de garantir a persistência no arquivo CSV.

Resumidamente, é um sistema Kanban funcional, simples e local, feito totalmente com Java e HTML/JS puro, sem dependências externas.
