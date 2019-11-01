```javascript
{
  entities: {
    post: {
      1: {
        id: 1,
        body: "umblrs",
        authorId: 11,
        private: false,
        hashtags: "#sup",
        comments: [1,23,4]
      },
      2: {
        id: 2,
        body: "what",
        authorId: 25,
        private: false,
        hashtags: "#yo",
        comments: [14,2,4]


      },
      3: {
        id: 3,
        body: "whatagain?",
        authorId: 11,
        private: false
        comments: [14]

      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        userPosts: [1, 3],        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        userPosts: [2],
      }
    },
    likes: {
      10: {
        likerId: 11,
        postId: 1,
      },
      11: {
        likerId: 25,
        postId: 1,
      },
      12: {
        likerId: 25,
        postId: 3,
      },
   comment: {
      43: {
        body: "hello",
        postId: 1,
      },
     31: {
        body:"nice",
        postID: 1,
      },
      12: {
        likerId: 25,
        postID: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```