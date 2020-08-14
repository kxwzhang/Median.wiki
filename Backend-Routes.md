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
* `DELETE /api/stories/:id` - delete a story

### **`comments`**
* `POST /api/comments` - write a comment
* `DELETE /api/comments/:id` - delete a comment

### **`follows`**
* `POST /api/follows` - follow an author
* `DELETE /api/follows/:id` - unfollow an author

### **`likes`**
* `POST /api/likes` - like a story or comment
* `DELETE /api/likes/:id` - unlike a story or comment

