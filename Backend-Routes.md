# Backend Routes
## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints 
### `users`
  * `GET /api/users/:id` - return user 
  * `POST/api/users` - sign up
### `session`
  * `POST/api/session` - log in
  * `DELETE/api/session` - log out 
### `photos`
  * `GET /api/photos` - return collection of photos 
  * `GET /api/photos/:photo_id` - return single photo
  * `POST /api/photos` - create single photo
  * `PATCH /api/photos/:photo_id` - update single photo
  * `DELETE /api/photos/:photo_id` - delete single photo
### `likes` 
  * `POST /api/photos/:photo_id/likes` - like a photo
  * `DELETE /api/photos/:photo_id/likes/:like_id` - unlike a photo
### `comments` 
  * `GET /api/comments` - return collection of comments 
  * `POST /api/comments` - create comment
  * `PATCH /api/comments/:comment_id` - update comment
  * `DELETE /api/comments/:comment_id` - delete comment
### `follows` 
  * `POST /api/photos/:user_id/follows` - follow a user
  * `DELETE /api/photos/:user_id/follows/:follows_id` - unfollow a user
