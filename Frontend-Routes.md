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
      
* `/photo/:photoId/queryString`
  * `PhotoDetail`
  * `CommentIndex`
  
    
* `/:username`
   * `ProfileComponent` 
   * `PhotoIndex` 
   * `CreatePhotoForm` (hidden)
   * `

* `/:username/galleries` 
   * `PhotoIndexItem` (thumbnail Link to="/:username/galleries/:gallery )

* `/:username/galleries/:gallery`
   * `PhotoIndex` (gallery) 

* `/:username/groups` 
  
* `/user/:userId/galleries/:gallery`
   * `GalleryIndex` 
   * `PhotoIndexItem`
* `/liked` 

* `/manage/upload` 
  * `CreatePhotoForm`
  * `EditPhotoForm`
  
* `/manage/public/`
  * `PhotoIndex`
  * `EditPhotoForm`
  
bonus 
* /messenger 
* /manage/public
* /blog

* `/popular`  
  * `PhotoIndex`
    * `PhotoIndexItem` 
      * `CommentIndex` 
