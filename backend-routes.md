# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `POST /api/users` - Sign up user's page
* `GET /apo/users/:id` - returns a user's info
* `PATCH /api/users/:id` - edits a user

### `projects`
* `GET /api/users/:id/projects` - return all projects for a user
* `GET /api/projects/:id` - returns a project's info
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edits a project
* `DELETE /api/projects/:id` - deletes a project

### `likes`
* `GET /api/likes` - return all likes
* `GET /api/likes/:id` - returns a single like
* `POST /api/likes` - creates a like relationship
* `PATCH /api/likes/:id` - edits a like
* `DELETE /api/likes/:id` - deletes a like

### `locations`
* `GET /api/locations` - return all locations
* `GET /api/locations/:id` - returns a location's info
* `POST /api/locations` - creates a location
* `PATCH /api/locations/:id` - edits a location
* `DELETE /api/locations/:id` - deletes a location

### `categories`
* `GET /api/categories` - return all categories
* `GET /api/categories/:id` - return a category


### `rewards`
* `GET /api/rewards` - return all rewards
* `POST /api/rewards` - creates a reward
* `GET /api/rewards/:id` - return a reward
* `PATCH /api/rewards/:id` - edits a reward
* `DELETE /api/rewards/:id` - delete a reward

### `items`
* `GET /api/items` - return all items
* `POST /api/items` - creates an item
* `GET /api/items/:id` - return an item
* `PATCH /api/items/:id` - edits an item
* `DELETE /api/items/:id` - delete an item


### `backings`
* `GET /api/backings` - return all backings
* `POST /api/backings` - creates a backing
* `GET /api/backings/:id` - return a backing
* `DELETE /api/backings/:id` - delete a backings



1. not sure if we need to get all users
2. Added like
3. Remove subcategories based on the schema changed
4. take out edit for backing
5. take out the edit and update from the category.
