# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### **`users`**
* `POST /api/users` - signup 
* `GET /api/users/:id` - return the user's information

### **`session`**
* `POST /api/session` - login
* `DELETE /api/session` - logout

### **`stories`**
* `GET /api/stories` - returns some stories
* `GET /api/stories/:id` - returns a story
* `POST /api/stories` - create a story
* `PATCH /api/stories/:id` - edit a story
* `DELETE /api/stories` - delete a story

### **`comments`**
* `POST /api/stories/:story_id/comments` - write a comment
* `DELETE /api/stories/:story_id/comments` - delete a comment

### **`follows`**
* `POST /api/users/:user_id/follows` - follow an author
* `DELETE /api/users/:user_id/follows` - unfollow an author

### **`likes`**
* `POST /api/stories/:story_id/likes` - like a story
* `DELETE /api/stories/:story_id/likes` - unlike a story
* `POST /api/comments/:comment_id/likes` - like a comment
* `DELETE /api/comments/:comment_id/likes` - unlike a comment

