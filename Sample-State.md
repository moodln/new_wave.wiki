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
              tourDates: [], 
              userId: 1,
              songId: 1,
              followerId: [1, 3],
              genreId: 1
            },
            2: { 
              id: 2, 
              name: 'igor', 
              hometown: 'balitmore',
              tourDates: ['may 1, 2022', 'july 3, 2022'],  
              userId: 3,
              songId: 2,
              followerId: [2, 3],
              genreId: 1
            },
          },
          songs: {
            1: { 
              id: 1, 
              title: 'lilac', 
              artistId: 1,
            },
            2: {
              id: 2, 
              title: 'cats', 
              artistId: 3, 
            }
          }, 
          genres: {
            1: { 
              id: 1, 
              name: 'electronic', 
              artistId: [1, 2]
            },
            2: {
              id: 2, 
              title: 'jazz', 
              artistId: [3] 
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
