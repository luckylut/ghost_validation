# Ghost – Validation no CRUD

## Sobre o projeto

Este projeto foi desenvolvido com Java e Spring Boot, com o objetivo de adicionar validações ao cadastro de usuários (CRUD).

## Tecnologias utilizadas

- Java 25
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Postman

## Validações adicionadas

Foram utilizadas algumas anotações para verificar os dados antes de salvar no banco:

- `@NotBlank`: impede que o nome fique vazio.
- `@Email`: verifica o formato do email.
- `@Size`: limita a senha entre 6 e 20 caracteres.
- `@CPF`: verifica se o CPF é válido.
- `@NotNull`: verifica se a idade não é nula.

## Implementação

Primeiramente, foi adicionada a dependência `spring-boot-starter-validation` no arquivo `pom.xml`.

Depois, foram utilizadas as anotações de validação na entidade `User`.

No `GhostController`, foi adicionado o `@Valid` no método POST, fazendo com que os dados sejam verificados antes de serem salvos no banco de dados.

## Testes realizados

Os testes foram feitos utilizando o Postman:

- **Dados inválidos:** a API retornou `400 Bad Request`, impedindo o cadastro.
- **Dados válidos:** a API retornou `200 OK`, confirmando o cadastro.

Também foi testada a consulta de usuários utilizando o método GET pelo navegador.

## Resultado

Com a implementação do Validation, o cadastro de usuários passou a verificar os dados recebidos antes de salvá-los no banco de dados.

A atividade ajudou a entender melhor como funcionam as validações no Spring Boot e como utilizar o Postman para testar uma API.


<img width="1273" height="826" alt="image" src="https://github.com/user-attachments/assets/c82e3460-8711-4035-bc5a-5899515e669e" />
