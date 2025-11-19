# run in https://dbdiagram.io/
```dbml

Project Test {
  database_type: 'SQLite',
  Note: 'Use prisma ORM, Column Type follow Prisma'
}

Table User {
  id Int [pk, increment]
  email String [unique]
  name  String
  password String
  createdAt Datetime [default: 'now()']
  updatedAt Datetime [note: '@updatedAt']
}

Table Post {
  id Int [pk, increment]
  title String
  content String
  authorId Int
  createdAt Datetime [default: 'now()']
  updatedAt Datetime [note: '@updatedAt']
}

Ref: Post.authorId > User.id [delete: cascade, update: no action]

Table RefreshToken {
  token String [unique]
  userId Int
  expiresAt Datetime
  createdAt Datetime [default: 'now()']
}

Ref: RefreshToken.userId > User.id [delete: cascade, update: no action]