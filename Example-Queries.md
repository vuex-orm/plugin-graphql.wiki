This page lists examples for all CRUD und custom queries, how to trigger them and how the query and variables  vuex-orm-apollo will send to youre GraphQL API look like. It should help you to align your API with the expectations of this plugin and get a quick overview how this plugin works.

For those examples we use very simple entities for a imaginary app where users can write and upvote comments.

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

```javascript
store.dispatch('entities/comments/fetch', { filter: { id: 42 }});
```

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



## fetch with complex filter

```javascript
store.dispatch('entities/comments/fetch', { filter: { userId: 42 }});
```

```graphql
query Comment($userId: ID!) {
  comments(filter: { userId: $userId }) {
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
{
  "id": 42
}
```


## fetch without ID filter

```javascript
store.dispatch('entities/comments/fetch');
```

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

```javascript
store.dispatch('entities/comments/persist', { id: 42 });
```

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
    "id": 42,
    "userId": 2,
    "text": "Hello World!",
    "createdAt": "2018-02-22 15:46:07",
    "updatedAt": "2018-02-22 15:46:07"
  }
}
```


## push

```javascript
store.dispatch('entities/comments/push', { data: { id: 42, userId: 2, text: 'Hello World!'} });
```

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
    "userId": 2,
    "text": "Hello World!"
  }
}
```

## destroy

```javascript
store.dispatch('entities/comments/destroy', { id: 42 });
```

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

## Custom  mutation

```javascript
store.dispatch('entities/comments/mutate', { mutation: 'upvoteComment', id: 17 });
```

```graphql
mutation UpvoteComment($id: ID!) {
  upvoteComment(id: $id) {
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
  "id": 17
}
```