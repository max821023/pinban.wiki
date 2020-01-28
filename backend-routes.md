# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user's username
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `boards`
+ `GET /api/boards` - returns all the boards that the signed in user has access to
+ `GET /api/boards/:id` - returns a board
+ `POST /api/boards` - creates a board
+ `PATCH /api/boards/:id` - edit a board
+ `DELETE /api/boards/:id` - remove a board

### `lists`
+ `GET /api/boards/:board_id/lists` - shows all the list in the board
+ `POST /api/boards/:board_id/lists` - create a new list
+ `PATCH /api/lists/:id` - edit a list

### `cards`
+ `GET /api/lists/:list_id/cards` - returns the cards specified by the list_id
+ `POST /api/lists/:list_id/:cards` - create a card
+ `GET /api/cards/:id` - return a card
+ `PATCH /api/cards/:id` - edit a card

### `comments`
+ `GET /api/comments` - return all comments that belong to a card
+ `POST /api/comments` - create a comment
+ `GET /api/comments/:id` - return a specific comment
+ `PATCH /api/comments/:id` - edit a specific comment
+ `DELETE /api/comments/:id` - delete a specific comment