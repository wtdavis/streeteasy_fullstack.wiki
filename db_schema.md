# Postgres Database Schema for streeteasy clone

## users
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

listings
price
type
has_many user_favorites

favorites join
user_id
listing_id

boroughs