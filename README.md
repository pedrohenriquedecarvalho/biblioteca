# Biblioteca CloudTech Solutions

API REST para gerenciamento de livros, desenvolvida com Java 21 e Spring Boot.

## Tecnologias utilizadas
- Java 21
- Spring Boot
- Maven
- JUnit 5
- MockMvc
- Docker
- GitHub Actions
- Railway

## Funcionalidades
- Listar livros
- Consultar livro por ID
- Cadastrar livros
- Alterar informações de livros
- Consultar documentação dos endpoints

## Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/` | Página inicial |
| GET | `/livros` | Listar livros |
| GET | `/livros/{id}` | Buscar livro por ID |
| POST | `/livros/cadastrar` | Cadastrar livro |
| PUT | `/livros/alterar/{id}` | Alterar livro |
| GET | `/documentacao` | Documentação da API |

## Executar localmente

Clone o repositório:

```bash
git clone https://github.com/pedrohenriquedecarvalho/biblioteca.git
```

Entre na pasta:

```bash
cd biblioteca
```

Execute a aplicação:

```bash
./mvnw spring-boot:run
```

No Windows, se necessário:

```bash
mvnw.cmd spring-boot:run
```

A aplicação estará disponível em:

http://localhost:8080

## Executar testes

```bash
./mvnw test
```

## Deploy

A aplicação está hospedada na Railway:

https://biblioteca-production-ed52f301.up.railway.app

## Testes

Os endpoints podem ser testados utilizando o Thunder Client no Visual Studio Code.

Os testes automatizados utilizam JUnit 5 e MockMvc.
## CI/CD
A aplicacao utiliza GitHub Actions para testes automatizados e Railway para deploy automatico apos a aprovacao da CI.
