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
### `likes` 
  * `POST /api/photos/:photo_id/likes - like a photo
  * `DELETE /api/photos/:photo_id/likes - unlike a photo
### `comments` 
  *
  *
### `follows` 
  *
  *
