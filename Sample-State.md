```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "hundred_acres",
        email: "jramos45@gmail.com"
        photo_ids: [1, 2, 3],
        follower_ids: [2], 
        following_ids: [2]
      },
      2: {
        id: 2,
        username: "rdale__400",
        email: "reberavi99@gmail.com"
        photo_ids: [4, 5], 
        follower_ids: [1, 3],
        following_ids: [1]
      }
      3: {
        id: 1,
        username: "bill@bill.net",
        email: "bill@bill.netnet"
        photo_ids: [],  
        follower_ids: [],
        following_ids: [1, 2]     
    },
    photos: {
      1: {
        id: 1,
        location: "Minsk, Belarus"
        description: "Blue Canon 70D 50mm USM II",
        image_url: "https://bit.ly/2oeO0jS"
        popular: false,
        author_id: 1,
        likes: [],
        comments: [1, 2]
      },
      2: {
        id: 1,
        location: "Fortaleza, Brazil"
        description: "untitled Nikon d3700",
        image_url: "https://bit.ly/2niZTp8"
        popular: false,
        author_id: 1,
        likes: [],
        comments: [5]
      },
      3: {
        id: 1,
        location: "Cairo, Egypt"
        description: "Grooves Canon 70D 50mm USM II",
        image_url: "https://bit.ly/2obPbka"
        popular: false,
        author_id: 1,
        likes: [],
        comments: []
      },
      4: {
        id: 1,
        location: "Rochester, New York"
        description: "took off this morning",
        image_url: "https://bit.ly/2mCwwh7"
        popular: true,
        author_id: 2,
        likes: [2, 3],
        comments: [3, 4]
      },
      5: {
        id: 1,
        location: "Brooklyn, New York"
        description: "Feeling blue",
        image_url: "https://bit.ly/2o9YP72"
        popular: true,
        author_id: 2,
        likes: [1],
        comments: []
      }
    },
    comments: {
      1: {
        id: 1,
        body: "great photo love bill" 
        author_id: 3,
        photo_id: 1
      },
      2: {
        id: 1,
        body: "i am sorry wrong picture this one is terrible bill" 
        author_id: 3,
        photo_id: 1 
        parent_comment_id: 1
      },
      3: {
        id: 1,
        body: "hello rebecca this is bill this one is a great photo i meant to comment here but i sent it somewhere else by mistake love bill" 
        author_id: 3,
        photo_id: 4
      }
      4: {
        id: 4,
        body: "Excellent as always" 
        author_id: 1,
        photo_id: 4
      }
      5: {
        id: 5,
        body: "Love the lighting here!" 
        author_id: 2,
        photo_id: 2
      }
    },
    Likes: {
      1: {
        id: 1
        user_id: 3,
        photo_id: 5,
      },
      2: {
        id: 2
        user_id: 1,
        photo_id: 4,
      },
      3: {
        id: 3
        user_id: 3,
        photo_id: 4,
      }
    },
    Follows: {
      1: {
        id: 1,
        following_id: 2 
        follower_id: 3,
      },
      2: {
        id: 2,
        following_id: 2 
        follower_id: 1,
      },
      3: {
        id: 3,
        following_id: 1 
        follower_id: 2,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    loggedOutError: ["Must be logged in to access this feature"],
    photoForm: ["Description cannot be blank"]
  },
  session: { currentUserId: 3 }
}

Q: keep likes as array on photo? 
Q: keep follows as array on users?
       Q: reference follow id or users following/being followed in array?