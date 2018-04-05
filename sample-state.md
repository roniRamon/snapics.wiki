# Sample State

```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        imageUrl: "star_trails.jpg",
        ownerId: 11,
        title: "Star trails",
        description: "North star in the sky",
        username: "user"
        tag: [3,4,6],
        comments: [1,9, 10]
        albums: [1,2]
      }
    },
    users: {
      11: {
        id: 11,
        username: "user",
        imgUrl: "userAvatar.jpg"
      }
    },
   comments: {
      3: {
        id: 3,
        body: "i like your view",
        authorId: 11,
        photoId: 1
      }
   },
   tags: {
     2: {
       id: 2,
       tagName: "sky" 
    }
   },
   albums:{
      1: {
       id: 1,
       title: "CA sky at night",
       description: "N/A",
       ownerId: 11,
       photos: [1, 2, 9, 11 ]
     }
   }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 57,
    username: "user",
    imgUrl: "userAvatar.jpg"
  }
}

```