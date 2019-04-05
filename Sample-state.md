
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: KidsTheseDays419,
        email: grumpygramps@aol.com,
        followIds: [2,3],
        followedByIds: [4],
        likedPostIds: [55],
        authoredPostIds: [1],
        profilePicUrl: "http://www.imgur.com/image=?2ohfu2ih4gfhkwb"
      }
    },
    posts: {
      1: {
        id: 1,
        type: "text",
        content: "Millennials only care about 'me me me'. Hence their love for 'memes'",
        likerIds: [2],
        authorId: 1
      }
    }
  },
  errors: {
    login: ["Invalid credentials"],
    registration: [],
    posts: ["Post cannot be blank"]
  },
  ui: {
    modal: {
      data: {
      },
      name: "create"
    }
  },
  session: {
    currentUser: 2
  }
}
```