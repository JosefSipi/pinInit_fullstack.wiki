## Backend Routes

### HTML
* GET/ StaticPagesController#root

### API Endpoints

#### `users`
* `GET /api/users/:id` - will get a specified user's profile information 
* `POST /api/users` - for creating a new user
* `DELETE /api/users/:id` - will delete a specified user

### `boards`
* `GET /api/users`
* `DELETE /api/boards/:id` - will delete a specified board

#### `pins`
* `POST /api/pins` - will create a new pin
* `GET /api/users/pins` - will retrieve all pins by a specific user
* `DELETE /api/pins/:id` - will delete a specified pin

#### `likes`
* `POST /api/likes` - this will create a new like
* `DELETE /api/likes/:id` - will remove a specified like

### `comments`
* `GET /api/` - will retrieve post specific comments
* `GET /api/comments/:id` - will retrieve a specified comment
* `POST /api/comments` - will create a new comments
* `PATCH /api/comments/:id` - will edit a specified comment
* `DELETE /api/comments/:id` - will remove a specified comment

