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
  * /
    * Home
      * view 
        * videoIndex
          * videoIndexItem

###  Main section routes for logged in users
  * /
    * Home
      * users
        * userId
      * view 
        * videoIndex
          * videoIndexItem 
