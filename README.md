# 📌 Pluck

Plataforma de organização de tarefas no estilo Kanban, permitindo criar, gerenciar e acompanhar atividades em diferentes estágios: **Criadas**, **Em Progresso** e **Concluídas**.

---

## 🚀 Sobre o projeto

O **Pluck** é um sistema de gerenciamento de tarefas desenvolvido com foco em organização e produtividade. Ele permite que usuários criem grupos de trabalho e organizem suas atividades de forma visual, utilizando o modelo Kanban com arrastar e soltar tarefas entre colunas.

Este projeto foi desenvolvido em equipe como parte de um trabalho acadêmico e já se encontra finalizado.

---

## 🛠️ Tecnologias utilizadas

* Java 17
* Spring Boot
* HTML5
* CSS3
* JavaScript
* Bootstrap
* PostgreSQL

---

## ⚙️ Funcionalidades

* Sistema de cadastro de usuários
* Sistema de login
* Criação e exclusão de grupos
* Criação de grupos
* Entrada em grupos existentes
* Criação e exclusão de tarefas
* Organização de tarefas em colunas Kanban:

  * Criadas
  * Em progresso
  * Concluídas
* Interface web responsiva

---

## 💻 Como executar o projeto

### 📌 Pré-requisitos

* Java JDK 17+
* PostgreSQL 14+
* Maven (ou wrapper `mvnw`)
* Git
* IDE (IntelliJ ou VS Code)

---

### 🗄️ Configuração do banco de dados

1. Abra o PostgreSQL (pgAdmin ou terminal)
2. Crie o banco:

```sql
CREATE DATABASE pluck_manager;
```

3. Configure o arquivo:

`src/main/resources/application.properties`

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/pluck_manager
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 📥 Clonando o repositório

```bash
git clone https://github.com/SEU_USUARIO/pluck-manager.git
cd pluck-manager
```

---

### ▶️ Executando o projeto

```bash
./mvnw clean install
./mvnw spring-boot:run
```

A aplicação ficará disponível em:

```
http://localhost:8080
```

---

## 👨‍💻 Equipe

* 3 integrantes (projeto desenvolvido em grupo)

---

## 📌 Status do projeto

✔️ Concluído

---

## ⚠️ Observações

* Certifique-se de que o PostgreSQL esteja em execução antes de iniciar o sistema.
* Não utilize credenciais reais em produção no arquivo `application.properties`.

---

## 📄 Licença

Projeto acadêmico sem fins comerciais.
