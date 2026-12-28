# Catálogo de produtos com Spring Boot, MongoDB e AWS

Projeto de estudo: API REST de categorias e produtos que publica os eventos do catálogo no Amazon SNS. Uma função Lambda processa as mensagens recebidas via SQS e atualiza o catálogo em JSON no Amazon S3.

## Tecnologias

- Java 17 e Spring Boot
- MongoDB
- AWS: SNS, SQS, Lambda (Node.js) e S3

## Endpoints

| Recurso | Rotas |
| --- | --- |
| Categorias | `GET`, `POST /api/category` · `PUT`, `DELETE /api/category/{id}` |
| Produtos | `GET`, `POST /api/product` · `PUT`, `DELETE /api/product/{id}` |

## Como executar

1. Tenha um MongoDB em `localhost:27017`.
2. Defina as variáveis de ambiente `AWS_KEY_ID` e `AWS_SECRET` e ajuste o ARN do tópico SNS em `application.properties`.
3. Rode a aplicação (porta 8090):

```bash
cd desafioAnotaAI
./mvnw spring-boot:run
```

A função Lambda está em `desafioAnotaAI/index.mjs`.
