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
| `project_name`   | string    | indexed, unique      |
| `title`       | string    |                    |
| `subtitle`       | string    | not null                  |
| `description`    | string    |                        |
| `risks`          | text      |                       |
| `goal`           | integer   |                       |
| `end_date`       | datetime  |                       |
| `location_id`    | integer   | not null, indexed, foreign key |
| `launch_date`    | datetime  |                       |
| `published`      | boolean   | not null                       |
| `founder_id`     | integer   | not null, indexed, foreign key |
| `catagory_id`    | integer   | not null, indexed, foreign key |
| `create_at`      | datetime  | not null                       |
| `update_at`      | datetime  | not null                       |
* index on `project_name`
* index on `founder_id`
* index on `location_id`
* index on `catagory_id` 
* `location_id` references `locations`
* `founder_id` references `users`
* `catagory_id` references `categories`

## **`likes`**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| is_like     | boolean   |                                |
| project_id  | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| create_at   | date      | not null                       |
| update_at   | date      | not null                       |
* index on `project_id`
* index on `user_id`
* `project_id  ` references `projects`
* `user_id` references `users`


## **`locations`**
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| `id`            | integer   | not null, primary key   |
| `location`      | string    | not null, index, unique |
| `create_at`     | datetime      | not null                |
| `update_at`     | datetime      | not null                |
* index on `location, unique: true`

## **`categories`**
| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| `id`            | integer   | not null, primary key   |
| `category_name` | string    | not null, index, unique |
| `parent_id` | integer    |      |
| `create_at`     | datetime      | not null                |
| `update_at`     | datetime      | not null                |
* index on `category_name, unique: true`
* `parent_id` references `categories` (note: categories will become a self-join table, the category has a parent means it is a subcategory. Otherwise, it is a parent category.)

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
| `title`      | text      | not null                       |
| `description`| text      |                                |
| `estimated_delivery`| date | not null
| `amount`     | float    | not null                       |
| `create_at`  | integer   | not null                       |
| `update_at`  | integer   | not null                       |
* index on `project_id`
* `project_id` references `projects`

## **`items`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `item_name` | string    | not null, indexed     |
| `project_id`| integer   | not null, index, primary key|
| `create_at` | datetime      | not null              |
| `update_at` | datetime      | not null              |
* index on `item_name`
* index on `project_id`
* `project_id` references `project_id`

## **`rewards_items`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `rewards_id` | integer  | not null, indexed, foreign key     |
| `items_id` | integer   | not null, indexed, primary key|
| `create_at` | datetime      | not null              |
| `update_at` | datetime      | not null              |
* joins-table of `rewards` and `items`
* index on `reward_id`
* index on `items_id`
* `rewards_id` references `rewards_id`
* `items_id` references `items_id`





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
* index on `reward_id`
* `backer_id` references `users`
* `reward_id` references `rewards`



1. Only need a subtitle, location, subcategory to start a project. 
2. Added `published` in `projects` because we need to know it is published or not. 
3. Project has access to both `rewards` and `items`, `rewards` can use `items` through their joins table
4. Create a location table, so that it is easy to build a drop-down in project creation.
5. Added a likes table, is_like can be true, false, or null. 
6. make categories a self-join table.