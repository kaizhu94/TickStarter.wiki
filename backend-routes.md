# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET /api/users` - for the User Search feature
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns user information and projects belong to this user

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`projects`**
* `GET /api/projects` - for the Project Search feature
* `GET /api/projects/:id` - returns the project information of this project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - updates this project
* `DELETE /api/projects/:id` - removes this project

### **`categories`**
* `GET /api/categories` - for the Category Search feature
* `GET /api/categories/:id` - returns projects belong to this category

### **`rewards`**
* `GET /api/rewards` - for the Reward Search feature
* `GET /api/rewards/:id`- returns a reward and backings belong to it
* `POST /api/rewards/:id` - created a reward
* `PATCH /api/rewards/:id` - updates a reward
* `DELETE /api/rewards/:id` - removes a reward

### **`backings`**
* `GET /api/backings` - for the Reward Search feature
* `GET /api/backings/:id`- returns a backing
* `POST /api/backings/:id` - created a backing

### **`updates`**
* `GET /api/rewards` - for the Update Search feature
* `GET /api/rewards/:id`- returns an update
* `POST /api/rewards/:id` - created an update
* `PATCH/api/rewards/:id` - updates an update

### **`comments`**
* `GET /api/comments` - for the Comment Search feature
* `GET /api/comments/:id`- returns a comment
* `POST /api/comments/:id` - created a comment
* `PATCH /api/comments/:id` - updates a comment
* `DELETE /api/commnets/:id` - removes a comment

