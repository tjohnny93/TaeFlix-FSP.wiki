## Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints

### `users`
* `GET /api/user/:id` - returns user information
* `POST /api/users` - sign up
### `session`
* `Post /api/session` - log in
* `DELETE /api/session` - log out
### `contents`
* `GET /api/contents` - returns all videos
* `GET /api/contents/:id` - returns single video
### `lists`
* `GET /api/lists` - returns all lists that belong to user
* `GET /api/lists/:id` - returns a single list
* `PATCH /api/list/:id` - updates a list 

