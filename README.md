# 📋 Tasks API — Flask CRUD

API REST desenvolvida em **Python com Flask**, com o objetivo de praticar o desenvolvimento de serviços backend e aplicar os conhecimentos adquiridos durante os estudos de Python na Rocketseat.

O projeto consiste em uma API para gerenciamento de tarefas, permitindo realizar operações de criação, consulta, atualização e exclusão de registros (CRUD).

## 🎯 Objetivo do projeto

Colocar em prática os fundamentos do desenvolvimento Backend utilizando Flask, compreendendo o funcionamento de uma API REST, o tratamento de requisições HTTP e a organização de uma aplicação Python.

## 🛠️ Tecnologias utilizadas

- **Python 3** — Linguagem de programação.
- **Flask 2.3.0** — Framework para desenvolvimento web.
- **Werkzeug 2.3.0** — Biblioteca utilizada pelo Flask.
- **Requests 2.31.0** — Realização de requisições HTTP durante os testes.
- **Pytest 7.4.3** — Framework para testes automatizados.

## ⚙️ Funcionalidades

A API disponibiliza operações para gerenciamento de tarefas:

- Criar uma nova tarefa;
- Listar todas as tarefas;
- Consultar uma tarefa específica pelo ID;
- Atualizar informações de uma tarefa;
- Excluir uma tarefa.

Cada tarefa possui os seguintes atributos:

| Atributo | Descrição |
|---|---|
| `id` | Identificador único da tarefa. |
| `title` | Título da tarefa. |
| `description` | Descrição da tarefa. |
| `completed` | Indica se a tarefa foi concluída. |

## 🔗 Endpoints da API

A API utiliza o endereço local `http://127.0.0.1:5000`.

| Método HTTP | Rota | Descrição |
|---|---|---|
| `POST` | `/tasks` | Cria uma tarefa. |
| `GET` | `/tasks` | Lista todas as tarefas. |
| `GET` | `/tasks/<id>` | Consulta uma tarefa específica. |
| `PUT` | `/tasks/<id>` | Atualiza uma tarefa. |
| `DELETE` | `/tasks/<id>` | Exclui uma tarefa. |

### Exemplo de criação de tarefa

**Requisição:**

```http
POST /tasks
Content-Type: application/json
```

**Corpo da requisição:**

```json
{
  "title": "Estudar Flask",
  "description": "Aprender a desenvolver APIs REST"
}
```

**Resposta:**

```json
{
  "message": "Nova Tarefa criada com sucesso",
  "id": 1
}
```

## 📁 Estrutura do projeto

```text
tasks-flask-crud/
│
├── models/
│   └── task.py
│
├── app.py
├── tests.py
├── requirements.txt
└── .gitignore
```

### Organização

- **models/task.py:** define a classe `Task`, responsável por representar as tarefas e converter seus dados para dicionários.
- **app.py:** contém a aplicação Flask, as rotas e a lógica das operações CRUD.
- **tests.py:** contém os testes automatizados das operações da API.
- **requirements.txt:** lista as dependências necessárias para executar o projeto.

## ▶️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/Carvalho-TJ/tasks-flask-crud.git
```

### 2. Acesse a pasta do projeto

```bash
cd tasks-flask-crud
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute a aplicação

```bash
python app.py
```

A API estará disponível em:

```text
http://127.0.0.1:5000
```

## 🧪 Testes automatizados

O projeto utiliza **Pytest** e **Requests** para testar as operações disponibilizadas pela API.

Com a aplicação Flask em execução, abra outro terminal na pasta do projeto e execute:

```bash
pytest -v
```

Os testes contemplam:

- Criação de tarefas;
- Listagem de tarefas;
- Consulta de tarefa específica;
- Atualização de tarefas;
- Exclusão de tarefas.

## 📚 Conceitos e conhecimentos praticados

Durante o desenvolvimento deste projeto, foram trabalhados os seguintes conceitos:

- Desenvolvimento de APIs REST;
- Criação e organização de rotas com Flask;
- Métodos HTTP (GET, POST, PUT e DELETE);
- Manipulação de requisições e respostas HTTP;
- Serialização de dados com JSON;
- Parâmetros dinâmicos nas rotas;
- Códigos de status HTTP;
- Organização de código utilizando módulos e classes;
- Operações CRUD;
- Testes automatizados com Pytest;
- Requisições HTTP utilizando Requests.

## ⚠️ Observação

Este projeto possui finalidade educacional. Atualmente, os dados das tarefas são armazenados em memória, utilizando uma lista Python.

Isso significa que os registros são perdidos quando a aplicação é reiniciada. O projeto ainda não utiliza banco de dados.

## 🎓 Aprendizados

Este projeto representa mais uma etapa da minha jornada de aprendizado em Python, avançando dos fundamentos da linguagem e da Programação Orientada a Objetos para o desenvolvimento Backend.

Através dele, pude compreender melhor como funciona uma API REST, como estruturar rotas, manipular requisições HTTP e implementar operações CRUD utilizando Flask.

O objetivo é continuar evoluindo na construção de aplicações Backend, aprofundando os conhecimentos em arquitetura, bancos de dados, testes e boas práticas de desenvolvimento.

## 👨‍💻 Autor

**Tiago Carvalho**

- GitHub: [@Carvalho-TJ](https://github.com/Carvalho-TJ)

---

⭐ Projeto desenvolvido para fins educacionais durante os estudos de Python e Flask na Rocketseat.
