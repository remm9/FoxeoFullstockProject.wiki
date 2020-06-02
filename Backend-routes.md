# Backend routes

##  HTML 
  * GET / StaticPagesController#root

## API Endpoints
  
  ### users
    * GET/api/users/:user_id - displays user personal information 
    * POST/api/users/ - allows to join the app

  ### session 
    * GET/api/session - allows to log in
    * DELETE/api/session - allows to log out

  ### videos 
    * GET/api/videos - returns last 10 videos
    * POST/api/videos - creates new video
    * GET/api/videos/:video_id - returns a video with the specified id
    * PATCH/api/videos/:video_id - edits a video with the specified id
    * DELETE/api/videos/:video_id - removes a video with the specified id

  ### comments
    * GET/api/videos/:video_id/comments - display all comments for the given video_id  
    * POST/api/videos/:video_id/comments - create new comment 
    * PATCH/api/videos/:video_id/comments/comment_id - edit comment with the given comment_id
    * DELETE/api/videos/:video_id/comments/comment_id - delete a particular comment

  ### likes 
    * GET/api/videos/:video_id/likes - all likes for the given video (will use to display total # of likes) 
    * POST/api/videos/:video_id/likes - add a like 
    * DELETE/api/videos/:video_id/like/like_id - remove a particular like

Note: did not include PATCH for likes because likes can only be added or removed.