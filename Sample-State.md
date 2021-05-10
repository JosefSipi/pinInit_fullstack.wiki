```js
{
       entities: {
             users: {
                   // an example of the info that a logged in user/current user state would have
                  1: {
                      id: 1,
                      email: "josefs37@yahoo.com",
                      fName: "Josef",
                      lName: "Sipiorski",
                      userName: "JosefSipiorski",
                      bio: "This is an example bio for the user JosefSipiorski",
                      age: 25,
                      avatarImage: "image URL",
                      createdAccount: 05/04/2021,
                  },
                   // this would be an example of state available to reference user's that aren't logged in
                  2: {
                      id: 2,
                      fName: "Josef",
                      lName: "Sipiorski",
                      userName: "JosefSipiorski",
                      bio: "This is an example bio for the user JosefSipiorski",
                      avatarImage: "image URL",
                  }
             },
             boards: {
                   9: {
                       id: 9,
                       ownerId: 1,
                       title: "MyGreenHouse",
                       description: "ideas for a green house",
                       pins: 5, // number of pins
                       followers: 33, // total number of followers will be                                                                      
                       ownerAvatar: "owner avatar URL"
                   },
                   13: {
                        id: 13,
                        ownerId: 1,
                        title: "Garden",
                        description: "garden ideas",
                        pins: 3, // number of pins
                        followers: 4, // total number of followers will be retrieved
                        ownerAvatar: "owner avatar URL" 
                   }
             },
             pins: {
                 13: {
                      id: 17,
                      pinnerId: 3,
                      title: "terracotta pots",
                      description: "a pile of old terracotta pots in a green house",
                      currentBoard: 4, // board on which it is being viewed
                      comments: 4, // number of comments on this pin
                      likes: 5, // number of like on this pin
                      liked: true, // boolean indicating if current user has liked the post
                      saved: true, // boolean indicating if current user has previously pinned it
                      followers: 5, // total number of followers will be retrieved
                      ownerAvatar: "owner avatar URL",
                      boardId: 4, // board on which it is pinned
                 }
             },
             comments: {
                      1: {
                           id: 1,
                           commenterId: 3,
                           body: "I need a garden like this",
                           likes: 4, // number of likes on this comments
                           dateCreated: 03/02/2021,
                           commenterAvatar: "commenter avatar URL",
                           commentable_id: 4, // id of "pin" or "comment"
                           commentable_type: "pin", // either "comment" or "pin" indicating on what the comment was made
                      }
             },
             follows: {
                    14: {
                         id: 14,
                         followerId: 1,
                         followeeId: 3,
                    }
             },
             Likes: {
                  1: {
                    id: 1,
                    liker_id: 5,
                    likeable_id: 3,
                    likeable_type: "comment"
                  },
                  2: {
                    id: 2,
                    liker_id: 4,
                    likeable_id: 2,
                    likeable_type: "like"
                  }
             }

       },

       ui: {
             loading: false, // a boolean indicating if content is currently in the process of loading
             modal: "signup" // would be false if modal isn't displayed or include; 
       },

       session: {
           currentUserId: 2 
       },

       errors: {
           login: [ "Invalid username or password" ],
           creatingPinBoard: [ "Invalid field" ]
       }
  

}
```