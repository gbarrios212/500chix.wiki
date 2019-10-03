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

* `/popular`  
  * `PhotoIndex`
    * `PhotoIndexItem` 
      * `CommentIndex` 
      
* `/photo/:photoId/queryString`
  * `PhotoDetail`
    
* `/:username`
   * `ProfileComponent` 
   * `PhotoIndex` 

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
  
* `/manage/all_photos/`
  * `PhotoIndex`
  * `EditPhotoForm`
  
bonus 
* /messenger 
* /manage/public
* /blog
