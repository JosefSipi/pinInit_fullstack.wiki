## Backend Routes

### HTML
* GET/ StaticPagesController#root

### API Endpoints

#### `users`
* `GET /api/users/:id` - will get a specified user's profile information
* `PATCH /api/users/:id` - will edit a specified user's profile
* `GET /api/users/` - will get all users
* `POST /api/users` - for creating a new user
* `DELETE /api/users/:id` - will delete a specified user

### `boards`
* `GET /api/boards` - will get all boards
* `GET /api/boards/:id` - will get a specified board
* `PATCH /api/boards/:id` - will edit a specified board
* `POST /api/boards` - will create a new board
* `DELETE /api/boards/:id` - will delete a specified board

#### `pins`
* `GET /api/pins/:id` - will get specified pin
* `POST /api/pins` - will create a new pin
* `PATCH /api/pins/:id` - will edit a pin (only if logged in as pin's pinner
* `DELETE /api/pins/:id` - will delete a specified pin

#### `boards_pins_joins`
* `POST /api/boards_pins_joins` - will create a new join triggered by pinning an existing pin to a board
* `DELETE /api/boards_pins_joins/:id` - will remove a specified pin from a board

#### `likes`
* `POST /api/likes` - this will create a new like
* `DELETE /api/likes/:id` - will remove a specified like

#### `comments`
* `GET /api/comments/:id` - will retrieve a specified comment
* `POST /api/comments` - will create a new comment
* `PATCH /api/comments/:id` - will edit a specified comment if logged in as comments author
* `DELETE /api/comments/:id` - will remove a specified comment if logged in as comments author

#### `session`
* `POST /api/session` - will log a user in
* `DELETE /api/session` - will log a user out