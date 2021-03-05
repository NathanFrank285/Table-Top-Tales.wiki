# **Database Schema**

## `users`

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | integer   | not null, primary key |
| name           | string    | not null, unique      |
| username       | string    | not null,             |
| email          | string    | not null, unique      |
| hashedPassword | varbinary | not null,             |
| created_at     | datetime  | not null              |
| updated-at     | datetime  | not null              |


## `comments`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| userId      | integer   | not null, foreign key |
| storyId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `story` table

## `stories`

| column name   | data type   | details               |
| ------------- | ----------- | --------------------- |
| id            | integer     | not null, primary key |
| title         | varchar(50) | not null,             |
| body          | string      | not null,             |
| picture       | string(url) | not null,             |
| userId        | integer     | not null, foreign key |
| created_at    | datetime    | not null              |
| updated-at    | datetime    | not null              |

* `userId` references `users` table

## `likes`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| storyId     | integer   | foreign key           |
| commentId   | integer   | foreign key           |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |
|             |           |                       |

* `userId` references `users` table
* `storyId` references `stories` table
* `commentId` references `comments` table

## `follows`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| followerId  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `followerId` references `users` table
* `userId` cannot equal `followerId`
