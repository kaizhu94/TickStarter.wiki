# Postgres Database Schema

## **`users`**
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `create_at`       | datetime  | not null                  |
| `update_at`       | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`projects`**
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `project_name`   | string    | not null, indexed, unique      |
| `description`    | string    | not null                       |
| `goal`           | integer   | not null                       |
| `pledged_amount` | integer   | not null                       |
| `end_date`       | date      | not null                       |
| `founder_id`     | integer   | not null, indexed, foreign key |
| `catagory_id`    | integer   | not null, indexed, foreign key |
| `create_at`      | datetime  | not null                       |
| `update_at`      | datetime  | not null                       |