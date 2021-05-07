```js
{
       entities: {
             users: {
                   // an example of the info that a logged in user/current user state would have
                  1: {
                      id: 1
                      email: "josefs37@yahoo.com"
                      FName: "Josef"
                      LName: "Sipiorski"
                      userName: "JosefSipiorski"
                      bio: "This is an example bio for the user JosefSipiorski"
                      age: 25
                      avatarImage: "image URL"
                      createdAccount: 05/04/2021
                  },
                   // this would be an example of state available to reference user's that aren't logged in
                  2: {
                      id: 2
                      FName: "Josef"
                      LName: "Sipiorski"
                      userName: "JosefSipiorski"
                      bio: "This is an example bio for the user JosefSipiorski"
                      avatarImage: "image URL"
                  }
             },
             boards: {
                   9: {
                       id: 9
                       ownerId: 1
                       title: "MyGreenHouse"
                       description: "ideas for a green house"
                       pins: [ 2, 4, 5, 33, 95, 44 ] // an array of pin id's on board from which we will also get the number of pins
                       followers: [ 2, 7, 8, 9, 44, 3, 13 ] // an array of follower, from which the total number of followers will be                                                                      
                       retrieved
                       ownerAvatar: "owner avatar URL" 
                   },
                   13: {
                        id: 13
                        ownerId: 1
                        title: "Garden"
                        description: "garden ideas"
                        pins: [ 32, 3, 2, 5 ] // an array of pin id's on board from which we will also get the number of pins
                        followers: [ 4, 3, 44, 19, 33 ] // an array of follower, from which the total number of followers will be retrieved
                        ownerAvatar: "owner avatar URL" 
                   }
             },
             pins: {
                 13: {
                      id: 17
                      oriAddedById: 1
                      currentBoard: 4 // board on which it is being viewed 
                      title: "terracotta pots"
                      description: "a pile of old terracotta pots in a green house"
                      comments: [2, 3, 4 ] // array of comment id's associated with pin
                      likes: [ 3, 4, 2 , 1 ] // array of like id's
                      liked: true // boolean indicating if current user has liked the post
                      saved: true // boolean indicating if current user has previously pinned it
                      followers: [ 4, 3, 44, 19, 33 ] // an array of follower, from which the total number of followers will be retrieved
                      ownerAvatar: "owner avatar URL" 
                 }
             },
             comments: {
                      1: {
                           id: 1
                           commenterId: 3
                           body: "I need a garden like this"
                           pinId: 88 // id of the pin on which the comment is made
                           likes: 4 // number of likes on this comments
                           dateCreated: 03/02/2021
                           commenterAvatar: "commenter avatar URL"
                      }
             },
             follows: {
                    14: {
                         id: 14
                         followerId: 1
                         followeeId: 3
                    }
             }

       },

       ui: {
             loading: false // a boolean indicating if content is currently in the process of loading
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