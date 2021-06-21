## The database schema for Tee-Up

## [Database Schema] (https://dbdiagram.io/d/60cd231c0c1ff875fcd582e2)

## `users`

|  column name   | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| firstName      | string    | not null                  |
| lastName       | string    | not null                  |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |