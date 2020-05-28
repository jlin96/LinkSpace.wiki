# HTML
* `GET / StaticPagesController#root`

# API Endpoints
### `users`
  * `GET /api/users` - returns a list of all users
  * `GET /api/users/:id` - returns a specific user
  * `GET /api/users/:user_id/friendship_requests` - returns a specific user friend's list
  * `GET /api/users/:user_id/posts` - returns all post relating to a specific user
  * `POST /api/users` - creates a new user
  * `PATCH /api/users/:id` - updates a user

### `session`
  * `POST /api/session` - logs in a user
  * `DELETE /api/session` - signs out a user

### `friendship_requests`
  * `POST /api/friendship_requests` - sends a friend request 
  * `DELETE /api/friendship_requests` - deletes a friend or cancels a friend request

### `posts`
  * `GET /api/posts/:post_id/comments` - returns all of a specific post's comments
  * `GET /api/posts/:id` - returns a specific post
  * `POST /api/posts` - creates a new post
  * `PATCH /api/posts/:id` - updates a post
  * `DELETE /api/posts/:id` - deletes a post

### `comments`
  * `POST /api/comments` - creates a new comment
  * `PATCH /api/comments/:id` - updates a comment
  * `DELETE /api/comments/:id` - deletes a comment

Notes: 
1) We do not need to ever get a specific comment or all comments, we will only ever need all comments related to a specific post.
2) When we make a request to the nested route to `posts` index action, we are not just getting posts a user made, we are also getting posts where the user is the receiver as well (used for user's wall).
