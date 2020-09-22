# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
**users**
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns specified users show page of personal information(username/videos/icon/about section/subscriptions(bonus))
* `GET /api/users/results?search_query=${user input}` - returns the users for the User/Channel Search feature

**session**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**videos**
* `GET /api/videos` - returns the home page of videos
* `GET /api/videos/results?search_query=${user input}` - for the Video Search feature
* `POST /api/videos` - create/upload video(s)
* `GET /api/videos/:id` - returns specified video show page displaying information such as likes/dislike counts, comments, description, uploader
* `PATCH /api/videos/:id` - edit a video
* `DELETE /api/videos/:id` - delete a video

**comments**(?)
* `POST /api/videos/:id/comments` - creates a comment on the video page
* `GET /api/videos/:id/comments` - grabs all comments for that video
* `PATCH /api/videos/:id/comments` - edit a comment
* `DELETE /api/videos/:id/comments` - delete a comment

**Likes**(?)
* `POST /api/videos/:id/likes` - creates a like on the video page
* `DELETE /api/videos/:id/likes` - delete a like

**Dislikes**(?)
* `POST /api/videos/:id/dislikes` - creates a dislike on the video page
* `DELETE /api/videos/:id/dislikes` - delete a dislike








