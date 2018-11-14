## `sessions_controller`
* `/api/session` POST
  * Log in an existing user
* `/api/session` DELETE
  * Log out the current user

## `users_controller`
* `/api/users` POST
  * Create a new user
* **(bonus)** `/api/users/:id` GET
  * Get info on a user when viewing their page

## `videos_controller`
* `/api/videos` POST
  * Create a new video under the current user's account
* `/api/videos/:id` DELETE
  * Delete a specific video
* `/api/videos` GET
  * Get info on all videos when showing the index
* `/api/videos/:id` GET
  * Get info on a specific video when viewing its page

## `comments_controller`
* `/api/videos/:id/comments` POST
  * Create a new comment on the current video with the current user
* `/api/comments/:id` POST
  * Create a new comment under an existing comment
* `/api/comments/:id` DELETE
  * Delete a comment

## `likes_controller`
* `/api/videos/:id/like` POST
  * Add a like or dislike to the video with the current user
* `/api/videos/:id/like` DELETE
  * Deletes the current like or dislike on the video with the current user

## `views_controller` (bonus)
* `/api/videos/:id/views` POST
  * Adds a view for the video by the current user

## `likes_controller` polymorphic (bonus)
* `/api/comments/:id/like` POST
  * Add a like or dislike to the comment with the current user
* `/api/comments/:id/like` DELETE
  * Deletes the current like or dislike on the comment with the current user

## `subscription_controller` (bonus)
* `/api/users/:id/subscribe` DELETE
  * Unsubscribe current user from user_id
