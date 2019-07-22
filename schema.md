# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |           
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
  
## `Restaurants`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `aboutme`            | text      | not null                       |
| `address`            | string    | not null,                      |
| `city`               | string    | not null, indexed              |
| `state`              | string    | not null                       |
| `zipcode`            | string    | not null                       |
| `phone`              | string    | not null,                      |
| `capacity`           | integer   | not null                       |
| `tag`                | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

- index on 'tag'
- index on 'name'
  
## `Reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `party_amount`    | integer   | not null                       |               
| `reservation_time`| datetime  | not null, indexed              |
| `reservation_date`| datetime  | not null,                      |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- `user_id` references `users`  
- `restaurant_id` references `restaurants`
- index on `[:restaurant_id, :user_id], unique: true`

## `Ratings and Reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `rating`          | integer   | not null                       |               
| `body`            | string    | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- 'user_id' references 'users'
- 'restaurant_id' references 'restaurants'
- index on '[:restaurant_id, :user_id], unique: true'

## `Favorites`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `restaurant_id`   | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

- 'user_id' references 'users'
- 'restaurant_id' references 'restaurants'
- index on '[:restaurant_id, :user_id], unique: true'
