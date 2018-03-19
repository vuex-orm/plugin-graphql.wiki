This page lists example queries how vuex-orm-apollo will send them to you're GraphQL API and should help you to align your API with the expectations of this plugin.

For those examples we use very simple entities for a imaginary app where users can write comments.

```
+----------------+          +----------------+
|      user      |          |     comment    |
+----------------+          +----------------+
| id             | <---+    | id             |
| firstname      |     +--- | userId         |
| lastname       |          | text           |
| email          |          | createdAt      |
| createdAt      |          | updatedAt      |
| updatedAt      |          +----------------+
+----------------+
```

## fetch with ID filter

```graphql
query Comment($id: ID!) {
  comment(id: $id) {
    id
    userId
    text
    createdAt
    updatedAt

    user {
      id
      firstname
      lastname
      email
      createdAt
      updatedAt
    }
  }
}
```

variables:

```json
{
  "id": 42
}
```

## fetch without ID filter

```graphql
query Comments() {
  comments() {
    nodes {
      id
      userId
      text
      createdAt
      updatedAt

      user {
        id
        firstname
        lastname
        email
        createdAt
        updatedAt
      }
    }
  }
}
```

variables:

```json
{ }
```

## persist

```graphql
mutation CreateComment($comment: CommentInput!) {
  createComment(comment: $comment) {
    id
    userId
    text
    createdAt
    updatedAt

    user {
      id
      firstname
      lastname
      email
      createdAt
      updatedAt
    }
  }
}
```

variables:

```json
{
  "comment": {
    "userId": 42,
    "text": "Hello World!",
    "createdAt": "2018-02-22 15:46:07",
    "updatedAt": "2018-02-22 15:46:07"
  }
}
```


## push


```graphql
mutation UpdateComment($id: ID!, $comment: CommentInput!) {
  updateComment(id: $id, comment: $comment) {
    id
    userId
    text
    createdAt
    updatedAt

    user {
      id
      firstname
      lastname
      email
      createdAt
      updatedAt
    }
  }
}
```

variables:

```json
{
  "id": 42,
  "comment": {
    "userId": 42,
    "text": "Hello World!",
    "createdAt": "2018-02-22 15:46:07",
    "updatedAt": "2018-02-22 15:46:07"
  }
}
```

## destroy

```graphql
mutation DeleteComment($id: ID!) {
  deleteComment(id: $id) {
    id
  }
}
```

variables:

```json
{
  "id": 42
}
```