# Sample State

```javascript
{ entries: {
       users: {
             1: { 
               id: 1,
               username: 'oreos123',
               createdPlaylistIds: [1, 2, 3],
               followedPlaylistIds: [4, 5, 6],
               friendIds: [2, 3, 4]
              }, 
             2: { 
               id: 2,
               username: 'twix123',
               createdPlaylistIds: [4, 5, 6],
               followedPlaylistIds: [1, 2, 3],
               friendIds: [1, 3, 4]
              }
       }, 
       songs: {
             1: { 
               id: 1,
               title: 'let it be',
               albumId: 1,
              }, 
             2: { 
               id: 2,
               title: 'hey Jude',
               albumId: 1
              }
       }, 
       albums: {
             1: { 
               id: 1,
               title: 'let it be',
               year: 1970,
               artist_id: 1,
               songIds: [1, 3],
               genre: "rock"
              }, 
             2: { 
               id: 2,
               title: 'hey Jude',
               year: 1970,
               artist_id: 1,
               songIds: [2, 4],
               genre: "rock"
              }
       }, 
       playlists: {
             1: { 
               id: 1,
               title: 'rap caviar',
               creatorId: 1,
               playlistSongIds: [7, 8, 9],
               followerIds: [10, 11, 12]
              }, 
             2: { 
               id: 2,
               title: 'coffetable jazz',
               creatorId: 2,
               playlistSongIds: [10, 11, 12],
               followerIds: [13, 14, 15]
              }
       }, 
       artists: {
             1: { 
               id: 1,
               name: 'The Beatles',
               albumIds: [1, 2]
              }, 
             2: { 
               id: 2,
               name: 'Drake',
               albumIds: [3, 12]
              }
       }, 
       ui: {
         loading: true/false
       },
       errors: {
         login: ["Incorrect email/username and password combination."],
         playlist: ["Playlist name cannot be blank."]
       },
       session: { currentUserId: 7 }
     }
}

       
```