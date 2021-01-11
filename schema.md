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
| `story`          | text      | not null                       |
| `risks`          | text      | not null                       |
| `goal`           | integer   | not null                       |
| `pledged_amount` | integer   | not null                       |
| `end_date`       | date      | not null                       |
| `founder_id`     | integer   | not null, indexed, foreign key |
| `catagory_id`    | integer   | not null, indexed, foreign key |
| `create_at`      | datetime  | not null                       |
| `update_at`      | datetime  | not null                       |
* index on `project_name`
* index on `founder_id`
* index on `catagory_id` 
* `founder_id` references `users`
* `catagory_id` references `categories`

## **`categories`**
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| `id`            | integer   | not null, primary key   |
| `category_name` | string    | not null, index, unique |
| `create_at`     | date      | not null                |
| `update_at`     | date      | not null                |
* index on `category_name, unique: true`

## **`backings`**
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `backer_id`      | integer   | not null, indexed, foreign key |
| `project_id`     | integer   | not null, indexed, foreign key |
| `backing_amount` | integer   | not null                       |
| `reward_id`      | integer   | not null                       |
| `create_at`      | date      | not null                       |
| `update_at`      | date      | not null                       |
* index on `backer_id`
* index on `project_id`
* `backer_id` references `users`
* `project_id` references `projects`
* `reward_id` references `rewards`

## **`rewards`**
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `project_id` | integer   | not null, indexed, foreign key |
| `reward`     | text      | not null                       |
| `min_amount` | integer   | not null                       |
| `max_amount` | integer   | not null                       |
| `create_at`  | integer   | not null                       |
| `update_at`  | integer   | not null                       |
* index on `reward_id`
* `project_id` references `projects`

## **`updates`**
| column name  | date type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `update`     | text      | not null                       |
| `project_id` | integer   | not null, indexed, foreign key |
| `create_at`  | date      | not null                       |
| `update_at`  | date      | not null                       |
* index on `project_id`
* `project_id` references `projects`

## **`comments`**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `comment`      | string    | not null                       |
| `project_id`   | integer   | not null, indexed, foreign key |
| `commenter_id` | integer   | not null, indexed, foreign key |
| `create_at`    | datetime  | not null                       |
| `update_at`    | datetime  | not null                       |
* index on `project_id`
* `project_id` references `projects`
* `commenter_id` references `users`