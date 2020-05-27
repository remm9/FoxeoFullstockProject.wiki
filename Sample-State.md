    {
      entities: {
        users: {
          3: {
            id: 3,
            username: "regular_fox",
            email: "specialfox@yahoo.com",
            created_video_Ids: [3, 8],        
          },
          34: {
            id: 34,
            username: "polar_fox",
            email: "another_winter@gmail.com",
            created_video_Ids: [26, 47],
          }
        },

    videos: {
      1: {
        id: 1,
        title: "watery waterfalls",
        description: "this video shows how waterfalls can be extremely watery",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_1",
        creatorId: 5,
      },
      2: {
        id: 2,
        title: "crossing oceans of time",
        description: "Video of me trying to cross the ocean. It took a long time",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_2",
        creatorId: 7,
      },
      3: {
        id: 3,
        title: "Swimming in Gowanus",
        description: "Don’t let people tell you these canals are not clean!",
        videoUrl: "http://s3-myregion.amazonaws.com/example-myawsbucket/video_3",
        creatorId: 5,
      }
    },

    videoLikes: {
      14: {
        likerId: 7,
        videoId: 1,
      },
      15: {
        likerId: 7,
        videoId: 1,
      },
      16: {
        likerId: 5,
        videoId: 3,
      },
	17: {
        likerId: 5,
        videoId: 2,
      }
   },

    videoComments: {
      21: {
        userId: 7,
        videoId: 1,
	body: “This could be the best waterfall video ever.”,
      },
      22: {
        userId: 7,
        videoId: 1,
        body: “I THOUGHT I know what a great water video was, but then I saw this one....”,
      },
      23: {
        userId: 5,
        videoId: 3,
        body: “So much water!”,
      }
  },
},
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    videoForm: ["Video title and description cannot be blank. You have failed to please Swimeo."],
  },
  session: { currentUserId: 7 }
}








},
    
  { entities: 
      { users: 

       { 12: { id: 12, username: "jimbo", email: "jimbo@danny.com", } }, videos: { 8: { title: "jackolanterns", description: " look at them all!", videoFileUrl: "http.//exampleHostedVideoURL.com/jacko" creatorId: 16 plays: 10490 }, 6: { title: "goblins and ghosts!", description: " don't watch alone! Muahahaha", videoFileUrl: "http.//exampleHostedVideoURL.com/goblins" creatorId: 20 plays: 905994 }


},
    comments: {
        19: {
            userId: 4,
            videoId: 6,
            body: "OOOH, SPOOKY!"
        }
        20: {
            userId: 9,
            videoId: 6,
            body: "my legs are shaking!"
        }
    },
    likes: {
        4: {
            likerId: 10,
            videoId: 6,
        }
        7: {
            likerId: 20,
            videoId: 6,
        }
    },
}
    ui: {
        loading: true/false
      },
    errors: {
    login: ["Incorrect email/password combination"],
    videoForm: ["Video title cannot be blank"],
    },
    session: { currentUserId: 3 }
}