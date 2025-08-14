Projeto UNINTER - Desenvolvimento Web Back End

Este projeto foi desenvolvido como parte da disciplina Desenvolvimento Web Back End da UNINTER.
O objetivo é criar uma aplicação simples de gerenciamento de tarefas utilizando Spring Boot, JPA e MySQL.

📌 Funcionalidades

Criar, listar e gerenciar tarefas.

Cada tarefa possui:

ID (gerado automaticamente)

Nome

Data de entrega

Responsável

Estrutura do projeto
src/main/java/com/br/uninter/uninter
│
├── Tarefa.java             # Entidade que representa a tabela de tarefas
├── TarefaRepository.java   # Interface para comunicação com o banco de dados
├── TarefaController.java   # Controller para expor os endpoints REST
└── UninterApplication.java # Classe principal da aplicação

