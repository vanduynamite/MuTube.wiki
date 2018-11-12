# Routes
## / 
* Titlebar component
  * Is always rendered
  * Has minor components
  * Fixed at the top
* Left-sidebar component
  * Is always potentially rendered
  * Local state which renders it is toggled by the user
* Main-index component
  * Only rendered on exact /
  * Basically a flexed list
## /login (exact)
* Login-form component
  * Always rendered
  * Partial with /signup, pass a parameter or two that will render specifics
* This must appear in a switch before / route
## /signup (exact)
* Login-form component
  * Always rendered
  * Partial with /login, pass a parameter or two that will render specifics
* This must appear in a switch before / route
## /upload
* Main-upload component 
  * Replaces main-index
  * Uploads a video
## /videos/:id
* Main-show streaming component
  * Always rendered 
  * Streams the video! 
* Right-sidebar component 
  * Always rendered 
  * Shows up next
* Video-details component 
  * Always rendered 
  * Has a bunch of subcomponents for various purposes
## /users/:id **(bonus)**
* Main-user component
  * Always rendered
  * On a switch with main-index
  * Has subcomponents 
# Component List
* Titlebar
  * Hamburger
  * Logo (link to index) 
  * Search bar
  * Search button
  * Upload video icon
  * Login button
    * Only if not logged in
  * User pic
    * Only if logged in
* Left-sidebar
  * Sections of the website
* Main-index
  * List of videos with details
  * Links to each video
* Login-form
* Main-user **(bonus)**
  * User info component 
  * Uploaded-videos component 
    * List of videos this user has uploaded
    * Links to each video
  * Liked-videos component
    * List of videos this user has liked
    * Links to each video 
  * Subscriptions component
    * List of users this user has subscribed to
    * Links to the users page 
* Main-upload
  * One big thing to upload to start
  * Has a footer
* Main-show 
  * Video stream
    * Video playback controls
  * Video details
    * Title
    * Views
    * Likes
    * Share
  * Channel details
    * Name
    * Video publish date 
    * Subscribe
  * Comments
    * Number of comments 
    * Sort by
    * New comment 
    * Existing comments
* Right-sidebar
  * List of up next
