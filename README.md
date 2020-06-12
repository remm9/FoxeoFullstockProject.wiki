
<img width="447" alt="Screen Shot 2020-06-12 at 10 03 44" src="https://user-images.githubusercontent.com/59717705/84511140-1541ea00-ac94-11ea-838c-204b94ec4934.png">

# Foxeo 

[Please visit live site](https://foxeo.herokuapp.com/)

### Foxeo is a Vimeo's clone and is intended for storing and viewing artistic videos.

### The site allows for:

  * A user is able to join/login
  * All users can watch videos
  * Logged in users can see a list of their own videos
  * Logged in users can upload a video

### Technology

  * PostgreSQL 12
  * Ruby/Rails
  * Node
  * React/Redux
  * HTML video

### Autoplay/mute issue

  As of 2018 Google Chrome do not allow autoplay on videos with sound which can be read about here [autoplay-policy-changes](https://developers.google.com/web/updates/2017/09/autoplay-policy-changes). In order to remedy this situation the following code was implemented:

    <img width="704" alt="Screen Shot 2020-06-12 at 11 07 17" src="https://user-images.githubusercontent.com/59717705/84517236-03187980-ac9d-11ea-9d5d-cf1bc2775c3e.png">




