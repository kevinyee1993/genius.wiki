```Javascript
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

   tracks: {
      1: {
        author_id: 30
        title:  "Somebody hire me"
        lyrics: "I know javascript I know rails hire me I won't fail"
      }
   },

    annotations: {
      1: {
        id: 1,
        body: "The lyrics are very deep",
        author_id: 30,
        track_id: 1
      },

      2: {
        id: 2,
        body: "This actually means this!",
        author_id: 24,
        track_id: 1
      },

      3: {
        id: 3,
        body: "This is a good lyric!",
        author_id: 30,
        track_id: 1
      }
    },

    trackComments: {
      1: {
        id: 1, 
        body: "Great song!",
        track_id: 1
        author_id: 30
      },

      2: {
        id: 2,
        body: "Someone hire this man!!",
        track_id: 1,
        author_id: 24
      }
    },

    annotationComments: {
      1: {
        id: 1,
        body: "They're not actually that deep",
        author_id: 24,
        annotation_id: 1,
      },

      2: {
        id: 2,
        body: "I agree, this IS a good lyric!",
        author_id: 30,
        annotation_id: 3,
      }
    },


    commentUpvotes: {
      1: {
        id: 1, 
        author_id: 24,
        comment_id: 1
      }
    },

    annotationUpvotes: {
      1: {
        id: 1, 
        user_id: 30, 
        annotation_id: 1
      }
    },

    ui: {
    },

    session: {
      currentUser: {
        id: 30,
        username: "stephcurry",
        img_url: "url.com"
      }
    },

    errors: {
      login: ["Incorrect username/password combination"],
      Annotation: ["Annotation body cannot be blank"],
      Lyrics: ["Lyrics cannot be blank"],
      Title: ["Title cannot be blank"]
    }
  }
}
```