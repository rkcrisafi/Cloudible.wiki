# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |             
| `location`        | string    | not null                  |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `library`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `book_id`         | integer   | not null, foreign_key     |
| `user_id`         | integer   | not null, foreign_key     |             
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `[:user_id, :book_id], unique: true`


## `books`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `image_url`          | string    | not null                       |
| `author`             | string    | not null                       |
| `narrator`           | string    | not null                       |
| `publisher`          | string    | not null                       |
| `audio`              |           |                                |
| `length`             | integer   | not null                       |
| `unabridged`         | boolean   | not null                       |
| `language`           | string    | not null                       |
| `summary`            | text      | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |


## `ratings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `book_id`         | integer   | not null, indexed, foreign key |
| `overall`         | integer   | not null                       |
| `performance`     | integer   | not null                       |
| `story`           | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `book_id` references `books`
+ index on `[:user_id, :book_id], unique: true`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null                       |
| `rating_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `rating_id` references  `rating`
