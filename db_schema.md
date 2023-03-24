# Postgres Database Schema for streeteasy clone

## Users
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

## Listings
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | bigint        | not null, primary key     |
| `lister_id`     | bigint        | not null, foreign key     |
| `price`         | bigint        | not null                  |
| `type`          | string        | not null                  |
| `location`      | bigint        | not null, indexed, unique |
| `capacity`      | bigint        | not null                  |
- index on `location, unique:true`
- `has_many user_favorites through favorites`
- `belongs_to user`


Favorites (join table
user_id
listing_id

boroughs