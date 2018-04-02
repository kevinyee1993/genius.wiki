```Javascript
{
  entities: {
    users: {
      30: {
        id: 30,
        username: "stephcurry",
        imgUrl: "url.com"
      },

      24: {
        id: 24,
        username: "lyricman2018",
        imgUrl: "url.com"
      }
    },

   tracks: {
      1: {
        authorId: 30
        title:  "Somebody hire me"
        lyrics: "I know javascript I know rails hire me I won't fail"
      }
   },

    annotations: {
      1: {
        id: 1,
        body: "The lyrics are very deep",
        authorId: 30,
        trackId: 1
      },

      2: {
        id: 2,
        body: "This actually means this!",
        authorId: 24,
        trackId: 1
      },

      3: {
        id: 3,
        body: "This is a good lyric!",
        authorId: 30,
        trackId: 1
      }
    },

    trackComments: {
      1: {
        id: 1, 
        body: "Great song!",
        trackId: 1
        authorId: 30
      },

      2: {
        id: 2,
        body: "Someone hire this man!!",
        trackId: 1,
        authorId: 24
      }
    },

    annotationComments: {
      1: {
        id: 1,
        body: "They're not actually that deep",
        authorId: 24,
        annotationId: 1,
      },

      2: {
        id: 2,
        body: "I agree, this IS a good lyric!",
        authorId: 30,
        annotationId: 3,
      }
    },


    commentUpvotes: {
      1: {
        id: 1, 
        authorId: 24,
        commentId: 1
      }
    },

    annotationUpvotes: {
      1: {
        id: 1, 
        userId: 30, 
        annotationId: 1
      }
    },

    ui: {
    },

    session: {
      currentUser: {
        id: 30,
        username: "stephcurry",
        imgUrl: "url.com"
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