# Routes

## Frontend Routes

`/login`

`/signup`

`/explore` - all photos, homepage

`/users/:userId` - user profile

`/photo/new `- add a new photo

`/photo/:photoId` - photo show

`/photo/:photoId/edit` - update a photo

`/albums ` - show all the user albums

`/album/:albumId` - album show

`/album/:albumId/edit` - update an album

***

## API Endpoints

### **`photos`** 

`GET /api/photos` - get all the photos (with tags array and comments array)(index)

`GET /api/photos/:id` - get a photo back (show)

`POST /api/photos` - create a new photo in the database (create)

`DELETE /api/photos/:id` - delete a photo (destroy)

`PATCH /api/photos/:id` edit photo info

### **`tags`**

`POST /api/photos/:id/tags` - create tag

`DELET /api/tags/:id` - remove a tag

### **`comments`**

`POST /api/photos/:id/comments` - create a comment

`PATCH /api/comments/:id` - edit a comment

`DELET /api/comments/:id` - remove a comment

### **`albums`**

`POST /api/albums` - create album

`GET /api/albums/:id` - get album 

`PATCH /api/albums/:id` - edit albums

`DELET /api/albums/:id` - remove albums

Note: comments and tags does not include a `GET` route because these routes will render `'api/photos/show'`

### **`users`**

`POST /api/users` - sign up