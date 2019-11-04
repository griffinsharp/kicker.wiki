# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out
### `users`
* `GET /api/users/:user_id` - returns the user's profile
* `POST /api/users` - sign up
### `projects`
* `GET /api/projects/:project_id` - returns a project page for a specific project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:project_id` - edits/updates a project 
* `DELETE /api/projects/:project_id` - deletes a project
### `categories`
* `GET /api/categories/:category_id` - returns all projects that belong to a category
### `rewards`
* `POST /api/rewards` - creates a rewards for a project
* `DELETE /api/rewards/reward_id` - deletes a rewards for a project



