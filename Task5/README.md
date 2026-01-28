# Задание 5. Проектирование GraphQL API

## Задание

Обсудили проблему с командой и приняли решение перевести REST API сервиса client-info на GraphQL.

## Решение

### Спецификация GraphQL
Основываясь на Swagger контракте client-inf, предлагается следующая спецификация GraphQL-контракта:

Client - корневая сущность, все остальные данные зависят от нее.
Потому Documents и Relatives будут ее вложенными сущностями:

```graphql
type Client {
  id: ID!
  name: String
  age: Int

  documents: [Document!]
  relatives: [Relative!]
}
```

Документы существуют только в контексте клиента:

```graphql
type Document {
  id: ID!
  type: String
  number: String
  issueDate: String
  expiryDate: String
}
```

Связи существуют только в контексте клиента:

```graphql
type Relative {
  id: ID!
  relationType: String
  name: String
  age: Int
}
```

### Примеры запросов

Только клиент:
```graphql
query {
  client(id: "123") {
    id
    name
  }
}
```

Клиент и его документы (было 2 REST-запроса, стал 1 GraphQL-запрос):
```graphql
query {
  client(id: "123") {
    name
    documents {
      type
      number
    }
  }
}
```

Всё сразу (было 3 REST-запроса, стал 1 GraphQL-запрос):
```graphql
query {
  client(id: "123") {
    name
    age
    documents {
      type
      number
      expiryDate
    }
    relatives {
      relationType
      name
    }
  }
}
```


