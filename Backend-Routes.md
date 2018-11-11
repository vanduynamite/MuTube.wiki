## `user` and `session`
* `/api/session/` POST
  * To log in an existing user
* `/api/session/` DELETE
  * To log out the current user
* `/api/users/` POST
  * To create a new user
* `/api/users/:id/` GET
  * To get info on a user when viewing their page

## `videos`
* `/api/videos/` POST
  * To create a new video under the current user's account
* `/api/videos/:id/` DELETE
  * To delete a video
* `/api/videos/` GET
  * To get info on all videos when showing the index
* `/api/videos/:id/` GET
  * To get info on a specific video when viewing its page
  * Also adds a view for the video

## `comments`
* `/api/videos/:id/comments/` POST
  * To create a new comment on the current video with the current user
* `/api/comments/:id/` POST
  * To create a new comment under an existing comment
* `/api/comments/:id/` DELETE
  * To delete a comment

## `video likes`
* `/api/videos/:id/like/:data/` POST
  * To add a like or dislike to the video with the current user
  * `:data` will be true or false depending on like or dislike 
* `/api/videos/:id/like/` DELETE
  * Deletes the current like or dislike on the video with the current user

## `comment likes` (bonus)
* `/api/comments/:id/like/:data/` POST
  * To add a like or dislike to the comment with the current user
  * `:data` will be true or false depending on like or dislike 
* `/api/comments/:id/like/` DELETE
  * Deletes the current like or dislike on the comment with the current user