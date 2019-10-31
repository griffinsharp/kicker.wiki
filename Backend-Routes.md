# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out
### `categories`
* `GET /api/categories/:category_name` - returns all projects that belong to a category
### `projects`
* `GET /api/projects/:project_name` - returns a project page for a specific project
* `POST /api/projects/:id` - creates a project
* `PATCH /api/projects/:id` - edits a project (Including rewards?)
* `DELETE /api/projects/:id` - deletes a project
### `rewards`
`GET /api/projects/project_id/rewards` - return all rewards for a project


