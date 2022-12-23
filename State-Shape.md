```js
 {
  entities: {
    posts: {
      1: {
        id: 1,
        hastag: "#blueberries #blue",
        content: img url of a blueberry,
        author_id: 1,
        num_likes: 1

      }
      2: {
        id: 2,
        hastag: "#cherry #red",
        content: "cherries are so pretty, they are so red",
        author_id: 1,
        num_likes: 0
      }
      3: {
        id: 3,
        hastag: "#cat #cute",
        content: video of a cat,
        author_id: 2, 
        num_likes: 0
      }
    }
    users: {
      1: {
        id: 1, 
        username: "patrick",
        profile_pic: 'patrick.png'
      }
      2: {
        id: 2,
        username: "thomas_boy",
        profile_pic: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
    likes: {
        1: {
           id: 1, 
           user_id: 2,
           post_id: 1
        }
    },

    comments: {
      
    }
  }
  ui: {
    loading: true/false,
    modal: true/false
  }
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Content of post cannot be blank"]
  }
  session: { currentUserId: 2 }
}

```

- I guess we don't need arrays of ids for has_many associations