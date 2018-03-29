TODO: Get the top line into the box 

{
  entities: {
    users: {
      30: {
        id: 30,
        username: "stephcurry",
        img_url: "url.com"
      },

      24: {
        id: 24,
        username: "lyricman2018",
        img_url: "url.com"
      }
    },

    annotations: {
      1: {
        id: 1,
        body: "The lyrics are very deep",
        author_id: 30,
        upvotes: 15,
        current_user_likes: true
      },

      2: {
        id: 2,
        body: "This actually means this!",
        author_id: 24,
        upvotes: 1,
        current_user_likes: true
      },

      3: {
        id: 3,
        body: "This is a good lyric!",
        author_id: 30,
        upvotes: 1052,
        current_user_likes: false
      }
    }

    comments: {
      1: {
        id: 1,
        body: "They're not actually that deep",
        author_id: 24,
        annotation_id: 1,
        upvotes: 23,
        current_user_likes: true
      },

      2: {
        id: 2,
        body: "I agree, this IS a good lyric!",
        author_id: 30,
        annotation_id: 3,
        upvotes: 256,
        current_user_likes: false
      }

    }

    ui: {
      errors: {
        login: ["Incorrect username/password combination"],
        Annotation: ["Annotation body cannot be blank"],
      }
    }
  }
}
