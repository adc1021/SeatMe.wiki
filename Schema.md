# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| phone_number    | string    | indexed, unique           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
+ index on `email, unique: true`
+ index on `phone_number, unique: true`
+ index on `session_token, unique: true`
+ `has_many reservations`
+ `has_many reviews`
+ `has_many saved_restaurants`

## restaurants 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| description | text      | not null              |
| address     | string    | not null              |
| menu        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
+ index on `name`
+ `has many reservations`
+ `has many reviews` 

