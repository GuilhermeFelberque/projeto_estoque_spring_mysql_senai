
# 📦 EstoquePro

**Sistema Web de Gerenciamento e Controle de Estoque**, desenvolvido utilizando Java, Spring Boot, MySQL e Thymeleaf.

O EstoquePro é uma aplicação web criada para facilitar o cadastro, acompanhamento e gerenciamento de produtos em estoque, oferecendo uma interface intuitiva e responsiva para o controle de mercadorias.

O projeto utiliza uma arquitetura baseada em Spring Boot, Spring Data JPA, MySQL e Thymeleaf, proporcionando uma aplicação organizada, funcional e de fácil manutenção.

---

## 🚀 Sobre o projeto

O sistema permite realizar as principais operações necessárias para o gerenciamento de um estoque, como:

- 📦 Cadastro de produtos;
- 🔎 Busca de produtos;
- 🏷️ Filtro por categoria;
- ⚠️ Identificação de produtos com estoque baixo;
- ➕ Entrada de unidades no estoque;
- ➖ Saída de unidades do estoque;
- ✏️ Edição de produtos;
- 🗑️ Exclusão de produtos;
- 📊 Visualização de indicadores do estoque;
- 💰 Cálculo do valor total dos produtos em estoque;
- 📱 Interface adaptada para diferentes tamanhos de tela.

## 🖥️ Funcionalidades

### 📊 Dashboard

O sistema apresenta uma visão geral do estoque por meio de indicadores, como:

- Total de produtos cadastrados;
- Quantidade total de unidades;
- Valor total do estoque;
- Produtos com estoque baixo;
- Quantidade de categorias cadastradas.

### 📦 Gerenciamento de produtos

Cada produto pode possuir as seguintes informações:

| Informação | Descrição |
|---|---|
| Nome | Nome do produto |
| Categoria | Categoria à qual o produto pertence |
| Preço | Valor unitário do produto |
| Quantidade | Quantidade disponível no estoque |

### 🔄 Controle de estoque

O sistema permite aumentar ou diminuir a quantidade disponível de cada produto diretamente pela interface.

Produtos com quantidade inferior a **5 unidades** são identificados automaticamente como estoque baixo.

---

## 🛠️ Tecnologias utilizadas

### Backend
- ☕ Java 17/21
- 🌱 Spring Boot
- 🌐 Spring Web
- 🗄️ Spring Data JPA
- 🐬 MySQL

### Frontend
- HTML5
- CSS3
- Thymeleaf

### Ferramentas
- Maven
- Git
- GitHub
- MySQL

---

## 📁 Estrutura do projeto

```text
estoque-pro-spring-boot/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── br/
│       │       └── com/
│       │           └── senai/
│       │               └── estoque/
│       │                   ├── controller/
│       │                   │   └── ProdutoController.java
│       │                   ├── model/
│       │                   │   └── Produto.java
│       │                   ├── repository/
│       │                   │   └── ProdutoRepository.java
│       │                   └── EstoqueApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   └── css/
│           │       └── estilo.css
│           ├── templates/
│           │   ├── index.html
│           │   └── editar.html
│           ├── application.properties
│           └── schema.sql
│
├── pom.xml
└── README.md
```

---

## 🗄️ Banco de dados

O projeto utiliza o **MySQL** como sistema de gerenciamento de banco de dados.

Antes de executar a aplicação, crie o banco de dados:

```sql
CREATE DATABASE IF NOT EXISTS estoque_senai;

USE estoque_senai;
```

A criação e atualização da tabela de produtos são gerenciadas pelo JPA/Hibernate.

---

## ⚙️ Configuração

No arquivo:

`src/main/resources/application.properties`

Configure as informações de acesso ao MySQL:

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/estoque_senai?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=sua_senha_aqui

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

⚠️ **Importante:** Substitua `sua_senha_aqui` pela senha configurada no seu MySQL.

---

## ▶️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/estoque-pro-spring-boot.git
```

### 2. Entre na pasta do projeto

```bash
cd estoque-pro-spring-boot
```

### 3. Configure o banco de dados

Crie o banco de dados no MySQL:

```sql
CREATE DATABASE estoque_senai;
```

Depois, configure o usuário e a senha no arquivo `application.properties`.

### 4. Execute a aplicação

Utilizando Maven:

```bash
mvn spring-boot:run
```

Ou execute diretamente a classe principal:

`EstoqueApplication.java`

### 5. Acesse o sistema

Abra o navegador e acesse:

```text
http://localhost:8080
```

---

## 🔄 Fluxo da aplicação

A aplicação utiliza uma arquitetura baseada no padrão MVC, integrando interface, processamento e persistência de dados.

```text
              ┌─────────────────┐
              │     Usuário     │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │    Interface    │
              │    Thymeleaf    │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Controller    │
              │   Spring Boot   │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Spring Data JPA │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │      MySQL      │
              └─────────────────┘
```

---

## 🎯 Objetivos do projeto

O projeto tem como principais objetivos:

- Aplicar conceitos de Programação Orientada a Objetos;
- Desenvolver uma aplicação web utilizando Java;
- Utilizar o framework Spring Boot;
- Trabalhar com persistência de dados;
- Integrar uma aplicação Java com MySQL;
- Implementar operações CRUD;
- Desenvolver uma interface web funcional;
- Praticar organização e estruturação de projetos.

---

## 📚 Conceitos aplicados

Durante o desenvolvimento foram utilizados conceitos como:

- Programação Orientada a Objetos (POO);
- Classes e objetos;
- Encapsulamento;
- Padrão arquitetural MVC;
- Operações CRUD;
- APIs e rotas HTTP;
- Persistência de dados;
- ORM com JPA/Hibernate;
- Banco de dados relacional;
- Integração Backend + Frontend;
- Templates com Thymeleaf;
- Desenvolvimento web responsivo.

---

## 📌 Status do projeto

🟢 **Em desenvolvimento**

O projeto possui as principais funcionalidades de gerenciamento de estoque implementadas e poderá receber novas funcionalidades e melhorias futuramente.

---

## 🔮 Possíveis melhorias

Algumas funcionalidades que podem ser adicionadas futuramente:

- 🔐 Sistema de login e autenticação;
- 👥 Controle de usuários;
- 📈 Gráficos e relatórios;
- 📋 Histórico de movimentações;
- 📄 Exportação de relatórios;
- 🔔 Sistema de notificações;
- 📊 Relatórios de entrada e saída;
- 📑 Paginação de produtos;
- 🏷️ Gerenciamento avançado de categorias.

---

## 👨‍💻 Autor

**Guilherme Felberque Eucaristico**

Projeto desenvolvido para fins acadêmicos e de aprendizado em desenvolvimento de sistemas.

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais e acadêmicos.
