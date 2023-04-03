# Postgres Database Schema for streeteasy clone

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
- index on `username, unique:true`
- index on `session_token, unique:true`
- `has_many favorited listings through favorites`
- `has_many listings`

## `listings`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | not null, primary key     |
| `lister_id`     | bigint        | not null, foreign key     |
| `building_id`    | bigint        | not null, indexed, foreign key |
| `price`         | bigint        | not null, indexed         |
| `type`          | string        | not null                  |
| `location`      | string        | not null, indexed, unique |
| `num_bedrooms`  | bigint        | not null                  |
| `num_baths`      | bigint       | not null                 |
| `borough`       | string        | not null, indexed         |
| `address`       | string        | not null                  |
| `description`   | text          |                           |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- `lister_id` references `users`
- index on `location, unique:true`
- `has_many user_favorites through favorites`
- `belongs_to user`

## `buildings` 
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
|`id`             | bigint        | not null, primary key|
|`location`       |string         | not null    |
| `address`       | string        | not null    |
| `name`          | string        | not null, indexed|
| `description`   | string        | not null    |
`has_many listings`

## `favorites` (join table)
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | bigint        | not null, primary key |
| `user_id`       | bigint        | not null, indexed, foreign key   |
| `listing_id`    | bigint        | not null, indexed, foreign key   |
| `created_at`    | datetime      | not null    |
| `updated_at`    |  datetime     | not null      |

- `user_id` references `users`
- `listing_id` references `listings`

