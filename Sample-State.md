    {
      entities: {
        users: {
          3: {
            id: 3,
            username: "regular_fox",
            email: "specialfox@yahoo.com",
            uploaded_video_ids: [4, 8],
            liked_videos_ids: [4],
          },
          34: {
            id: 34,
            username: "polar_fox",
            email: "another_winter@gmail.com",
            uploaded_video_ids: [26, 47],
            liked_videos_ids: [26, 47],
          }
        },

        videos: {
          4: {
            id: 4,
            video_title: "nice foxes",
            video_description: "foxes are super friendly during spring months",
            video_url: "https://www.youtube.com/watch?v=czG1KeL8Gv4",
            owner_id: 3,
            play_count: 29,
          },
          26: {
            id: 26,
            video_title: "fox and cheese",
            video_description: "there is never enough of cheese",
            video_url: "https://www.youtube.com/watch?v=Kr58nUfsKsA",
            owner_id: 34,
            play_count: 192
          },
        },

        comments: {
          13: {
            author_id: 15,
            video_id: 4,
            body: “What a beautiful fox.”,
          },
          18: {
            author_id: 18,
            video_id: 26,
            body: “She sounds like my girlfriend when I run out of money!”,
          },
          33: {
            author_id: 39,
            video_id: 26,
            body: "Me, me and only me!!!”,
          },
        },
        
        likes: {
          12: {
            video_id: 4,
            liker_id: 15,
          }, 
          23: {
            video_id: 26,
            liker_id: 18,
          },                   
        },

        ui: {
          loading: true/false
          modal: log in pop-up
          modal: join in pop-up
        },

        errors: {
          login: ["Incorrect email/password combination"],
          videoForm: ["Please provide a title for your video "],
        },
        session: { currentUserId: 3 }
    }
