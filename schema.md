# Postgres Database Schema

## **`users`**
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null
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
| `subtitle`       | string    | not null                       |
| `description`    | string    | not null                       |
| `risks`          | text      | not null                       |
| `goal`           | integer   | not null                       |
| `end_date`       | datetime  | not null                       |
| `location`       | string    | not null                       |
| `launch`         | boolean   | not null                       |
| `founder_id`     | integer   | not null, indexed, foreign key |
| `subcatagory_id`    | integer   | not null, indexed, foreign key |
| `create_at`      | datetime  | not null                       |
| `update_at`      | datetime  | not null                       |
* index on `project_name`
* index on `founder_id`
* index on `catagory_id` 
* `founder_id` references `users`
* `subcatagory_id` references `subcategories`

## **`categories`**
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| `id`            | integer   | not null, primary key   |
| `category_name` | string    | not null, index, unique |
| `create_at`     | datetime      | not null                |
| `update_at`     | datetime      | not null                |
* index on `category_name, unique: true`

## **`subcategories`**
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `subcategpry_name` | string    | not null, indexed, foreign key |
| `category_id`      | integer   | not null, indexed, foreign key |
| `create_at`        | datetime      | not null                       |
| `update_at`        | datetime      | not null                       |
* index on `subcategory_name, unique: true`
* `category_id` references `categories`

## **`rewards`**
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `project_id` | integer   | not null, indexed, foreign key |
| `reward`     | text      | not null                       |
| `min_amount` | float     | not null                       |
| `create_at`  | integer   | not null                       |
| `update_at`  | integer   | not null                       |
* index on `project_id`
* `project_id` references `projects`

## **`items`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `item_name` | string    | not null, indexed     |
| `create_at` | datetime      | not null              |
| `update_at` | datetime      | not null              |

## **`reward_items`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `reward_id` | integer   | not null, indexed, foreign key |
| `item_id`   | integer   | not null, indexed, foreign key |
| `create_at` | datetime      | not null                       |
| `update_at` | datetime      | not null                       |
* index on `reward_id`
* index on `item_id`
* `reward_id` references `rewards`
* `item_id` references `items`

## **`backings`**
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `backer_id`      | integer   | not null, indexed, foreign key |
| `backing_amount` | float     | not null                       |
| `reward_id`      | interger  | not null, indexed, foreign key |
| `create_at`      | datetime      | not null                       |
| `update_at`      | datetime      | not null                       |
* index on `backer_id`
* `backer_id` references `users`
* `reward_id` references `rewards`

