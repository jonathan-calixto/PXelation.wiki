```{
 entities: {
    users: {
      1: {
        id: 1,
        username: "nathan0922",
        email: "draven@gmail.com",
        photos: [1, 2, 6, 8],
        follower_ids: [5, 10],
        liker_ids: [16, 21],
        comment_ids: [209, 677, 989],
        gallery_id: [5, 6]
      },
      2: {
        id: 2,
        username: "the_one_and_only",
        email: "nami@gmail.com",
        photos: [8, 12, 22],
        follower_ids: [8, 10],
        liker_ids: [5, 22],
        comment_ids: [],
        gallery_id: []
      },
      3: {
        id: 3,
        username: "BobbyNoName22",
        email: "bobbynoname21@gmail.com",
        photos: [],
        follower_ids: [],
        liker_ids: [],
        comment_ids: [],
        gallery_id: []
      }
    },
    photos: {
      1: {
        id: 1,
        title: "Fire and Ice",
        description: "An active volcano erupting in the middle of the Antartic Ocean",
        location: "Antartica",
        category: "Landscapes",
        photographer_id: 4,
        comment_ids: [2, 8, 22, 89]
      },
      2: {
        id: 2,
        title: "Jane and Jeffrey",
        description: "A beautiful couple, a beautiful marriage",
        category: "Portrait",
        location: "New York City",
        photographer_id: 2,
        comment_ids: [33, 36, 39, 55, 62]
      },
    },
    comments: {
      1: {
        id: 1,
        photo_id: 8,
        commenter_id: 4
      },
      2: {
        id: 2,
        photo_id: 10,
        commenter_id: 13
      }
    }
  }```