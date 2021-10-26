    {             
       entities: {.   
          users: {.   
            1: {.   
              id: 1,     
              email: 'homergabby@email.com',    
          username: 'papaya',
          name: 'maia', 
          artist: true,
         },
        2: { 
          id: 2, 
          email: 'moodln@email.com',
          username: 'moodln',
          name: 'maddie', 
          artist: false,
         },
        3: { 
           id: 3, 
          email: 'igor@email.com',
          username: 'igorigor',
          name: 'igor', 
          artist: true,
         },
       },
       artists: {
        1: { 
          id: 1, 
          name: 'maia', 
          hometown: 'new york',
          tour_dates: null, 
          user_id: 1,
          song_id: 1,
          follower_id: [1, 3],
          genre_id: 1
         },
        2: { 
          id: 2, 
          name: 'igor', 
          hometown: 'balitmore',
          tour_dates: ['may 1, 2022', 'july 3, 2022'],  
          user_id: 3,
          song_id: 2,
          follower_id: [2, 3],
          genre_id: 1
         },
       },
       songs: {
        1: { 
          id: 1, 
          title: 'lilac', 
          artist_id: 1,
          },
        2: {
          id: 2, 
          title: 'cats', 
          artist_id: 3, 
          }
        }, 
       genres: {
        1: { 
          id: 1, 
          name: 'electronic', 
          artist_id: [1, 2]
          },
        2: {
          id: 2, 
          title: 'jazz', 
          artist_id: [3] 
          }
        }, 
        ui: {
         loading: true/false, 
         modal: true/false
        }, 
        errors: {
         login: ['Incorrect username/password combination!'],
        songForm: ['Title cannot be blank'],
        }, 
        session: { currentUserId: 25 }
 }
