* `Root`
  * `App`
    * `NavBar` 
    * `Main` 
    * `Footer`

* `/`
  * IF LOGGED OUT `Splash`
  * IF LOGGED IN `PhotosIndex`

* `/login`
  * `CreateSessionFormContainer`
    * `CreateSessionForm`

* `/signup` 
  * `CreateUserFormContainer`
    * `CreateUserForm`

* `/:username`
   * `ProfileComponent` 
      * `AvatarComponent` 
   * `UserPhotoIndex`
      * `UserPhotoIndexItem` 
   * `CreatePhotoFormContainer` (hidden)
      *`CreatePhotoForm` (hidden)

* `/:username/galleries`
   * `GalleryPhotoThumbnailsIndex
     * `GalleryPhotoThumbnailsItem` (thumbnail Link to="/:username/galleries/:gallery )

* `/:username/galleries/:gallery`
   * `GalleryPhotoIndex` 
    * `GalleryPhotoIndexItem` 

* `/photo/:photoId/queryString`
  * `PhotoShow`
    * `CommentIndex`
      * `CommentIndexItem`
    * `PhotoInfoComponent`
      * `DescriptionComponent` 
      * `LikesComponent

* `/liked` 
  * `LikedPhotoIndex`
    * `LikedPhotoIndexItem`

* `/manage/upload` 
  * `PostPhotoForm
  * `CreatePhotoFormContainer`
    * `CreatePhotoForm`
  * `EditPhotoFormContainer`
    * `EditPhotoForm`
  
* `/manage/public/`
  * `UserPhotoIndex`
  * `EditPhotoFormContainer`
    * `EditPhotoForm`
  
bonus 
* `/messenger` 
    * `MessageComponent`
* `/blog`
  * `ArticleComponent`
    * `CommentIndex` 
      * `CommentIndexItem`
* `/popular`  
  * `PhotoIndex`
    * `PhotoIndexItem` 
      * `CommentIndex` 
