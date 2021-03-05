# **Database Schema**

## `users`

| column name    | data type   | details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| name           | string      | not null              |
| username       | string      | not null, unique      |
| email          | string      | not null, unique      |
| hashedPassword | varbinary   | not null              |
| biography      | string      |                       |
| avatarUrl      | string(url) |                       |
| created_at     | datetime    | not null              |
| updated-at     | datetime    | not null              |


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

| column name | data type   | details               |
| ----------- | ----------- | --------------------- |
| id          | integer     | not null, primary key |
| title       | varchar(50) | not null              |
| body        | string      | not null              |
| picture     | string(url) |                       |
| userId      | integer     | not null, foreign key |
| created_at  | datetime    | not null              |
| updated-at  | datetime    | not null              |

* `userId` references `users` table

## `likes`

| column name | data type | details                             |
| ----------- | --------- | ----------------------------------- |
| id          | integer   | not null, primary key               |
| userId      | integer   | not null, foreign key               |
| storyId     | integer   | foreign key, this or commentId null |
| commentId   | integer   | foreign key, this or storyId null   |
| created_at  | datetime  | not null                            |
| updated-at  | datetime  | not null                            |
|             |           |                                     |

* `userId` references `users` table
* `storyId` references `stories` table
* `commentId` references `comments` table
* `commentId` or `storyId` null, but not both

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
