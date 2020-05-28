# Frontend Routes

The app has a splash page and a logged-in/demo section:

## Root
 
 * ## App
  * ### Splash page
    * NavBar 
    * (splash content displayed here)
  * ### Main content
    * NavBar
    * SideBar
    * (main content displayed here)

***

###  Splash route
  * / 
    * Splash (join-in and log-in are rendered by using modal)

###  Main section routes for demo users
  * /my_feed
    * videoIndex
      * videoIndexItem

###  Main section routes for logged in users
  * /users/:user_id
    * personalProfile
    * videoIndex
      * videoIndexItem 
  
  * /videos/upload
    * videoForm

  * /videos/:video_id
    * videoShow

  * /videos/:video_id/delete
    * videoDeleteForm

  * /comments/create
    * commentForm

  * /comments/:comment_id
    * commentShow

  * /likes/new
    * likeForm

  * /likes/:likes_id
    * likeShow
