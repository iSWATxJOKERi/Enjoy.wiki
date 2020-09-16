# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
**users**
* `GET /api/users` - returns the user information and for the User/Channel Search feature
* `POST /api/users` - sign up
* `GET /api/users/${username}` - returns specified users show page displaying information pertaining to that user

**session**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**videos**
* `GET /api/videos` - returns the home page of videos
* `GET /api/results?search_query=${user input}` - for the Video Search feature
* `POST /api/videos` - create/upload video(s)
* `GET /api/videos/:id` - returns specified video show page displaying information pertaining to that video
* `PATCH /api/videos/:id` - edit a video
* `DELETE /api/videos/:id` - delete a video

**comments**(?)
* `POST /api/videos/:id/comments` - creates a comment on the video page
* `GET /api/videos/:id/comments/:id` - returns specified video show page displaying information pertaining to that video
* `PATCH /api/videos/:id/comments/:id` - edit a comment
* `DELETE /api/videos/:id/comments/:id` - delete a comment

**video likes**(?)
* `POST /api/videos/:id/video_likes` - creates a like on the video page
* `DELETE /api/videos/:id/video_likes/:id` - delete a like

**comment likes**(?)
* `POST /api/videos/:id/comments/:id/comment_likes` - creates a like on the comment on the video page
* `DELETE /api/videos/:id/comments/:id/comment_likes/:id` - delete a like on the comment on the video page

**video dislikes**(?)
* `POST /api/videos/:id/video_dislikes` - creates a dislike on the video page
* `DELETE /api/videos/:id/video_dislikes/:id` - delete a dislike

**comment dislikes**(?)
* `POST /api/videos/:id/comments/:id/comment_dislikes` - creates a dislike on the comment on the video page
* `DELETE /api/videos/:id/comments/:id/comment_dislikes/:id` - delete a dislike on the comment on the video page






