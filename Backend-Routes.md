# Backend Routes
## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints 
### `users`
  * `POST/api/users` - sign up
### `session`
  * `POST/api/session` - log in
  * `DELETE/api/session` - log out 
### `photos`
  * `GET /api/photos` - returns collection of photos 
  * `GET /api/photos/:photo_id` - returns single photo
  * `POST /api/photos` - create single photo
  * `PATCH /api/photos/:photo_id` - updates single photo
  * `DESTROY /api/photos/:photo_id` - deletes single photo
### `likes` 
  * `POST /api/photos/:photo_id/likes` - like a photo
  * `DELETE /api/photos/:photo_id/likes` - unlike a photo
### `comments` 
  * `GET /api/comments` - returns collection of comments 
  * `POST /api/photos` - create single photo
  * `PATCH /api/comments/:comment_id` - updates comment
  * `DESTROY /api/comments/:comment_id` - deletes comment
### `follows` 
  Not sure how to fill this one out
