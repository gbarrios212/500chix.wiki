* `Root`
  * `App`
    * `NavBar` 
    *  Main 
    * `Footer`

* `/`
  * IF LOGGED OUT `splash`
  * IF LOGGED IN `PhotosIndex`

* `/login`
  * `SessionForm`

* `/signup` 
  * `SessionForm` 
      
* `/:username`
   * `ProfileComponent` 
   * `PhotoIndex` 
   * `CreatePhotoForm` (hidden)

* `/:username/galleries` 
   * `PhotoIndexItem` (thumbnail Link to="/:username/galleries/:gallery )

* `/:username/galleries/:gallery`
   * `PhotoIndex` (gallery)
    * `PhotoIndexItem` 

* `/photo/:photoId/queryString`
  * `PhotoIndexItem`
  * `CommentIndex`

* `/liked` 
  * `PhotoIndex`
    * `PhotoIndexItem`

* `/manage/upload` 
  * `CreatePhotoForm`
  * `EditPhotoForm`
  
* `/manage/public/`
  * `PhotoIndex`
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
