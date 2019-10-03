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

* 
* `/popular`  
  * `photoIndex`
    * `photoIndexItem` 
      * `commentDetail` 
      
* `/photo/:photoId/queryString`
  * `PhotoDetail`
    
  
* `/:username`
   * `ProfileComponent` 
   * `PhotoIndex` 
   *onClick - Followers
   *onClick - Following 

* `/:username/galleries` 
   * Link to="/:username/galleries/:gallery 

* `/:username/galleries/:gallery`
   * `PhotoIndex` (gallery) 

* `/:username/groups` 
  

* `/user/:userId/galleries/:gallery`
   * `GalleryIndex` 
   * `photoIndexItemComponent`
* `/liked` 

* `/manage/upload` 
  * `CreatePhotoForm`
  
bonus 
* /messenger 
* /manage/public
* /blog
