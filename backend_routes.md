# API Endpoints
### session
* **`POST /api/session`** - sign in
* **`DELETE /api/session`** - sign out

### user
* **`GET /api/users`** - user information
* **`POST /api/users`** - sign up

### posts
* **`GET /api/posts`** -posts made by current user
* **`GET /api/posts/:post`** - get post by its ID from current user (do i need to include user info in this route?uic)
* **`POST /api/posts`** - create a new post
* **`PATCH /api/posts/:post_id`** - edit post information
* **`DELETE /api/posts/:post_id`** - delete post

### likes
* **`GET /api/likes`** - likes by current user
* **`GET /api/likes/:like_id`** - get like by its id
* **`POST /api/like`** - create a new like
* **`DELETE /api/likes/:like_id`** - delete channel

### comments
* **`POST /api/comments`** - create a new comment
* **`PATCH /api/comments/:comment_id`** - edit a comment
* **`DELETE /api/comments/:comment_id`** - delete a comment

### follows
* **`GET /api/follows`** - get users current user follows
* **(how to get list of people who follow user?)
* **`POST /api/follows`** - create a new follow
* **`DELETE /api/follows/:id`** - delete a follows
