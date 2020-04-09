# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ `users` have many `boards`
+ `users` have many `comments`
  
## `boards`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `board_background`   | string    | optional                       |
| `description`        | text      | optional                       |
| `archived`           | boolean   | not null                       |
| `creator_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ `boards` belong to a creator
+ `boards` have many members
+ `boards` have many lists
  
## `lists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `board_id`        | integer   | not null, indexed, foreign key | 
| `archived`        | boolean   | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `board_id` references `boards`  
+ `lists` have many cards

## `cards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `description`     | text      | optional                       |
| `list_id`         | integer   | not null, indexed, foreign key | 
| `due_date`        | datetime  | optional                       |
| `archived`        | boolean   | not null                       |            
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `list_id` references `lists` 
+ `cards` belongs to a list
+ `cards` have many comments
+ `cards` can have a due date

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | text      | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `card_id`         | integer   | not null, indexed, foreign key | 
| `due_date`        | datetime  | optional                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users` 
+ `card_id` references `cards` 
+ `comments` belongs to an author
+ `comments` belongs to a card