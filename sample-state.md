```
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "Kelly Chung",
        imageUrl: "...",
        tracks: 4,       // shows number of tracks, for search page
        followers: 3
      },
      2: {
        id: 2,
        name: "Matthew Buckner",
        imageUrl: "...",
        tracks: 12,
        followers: 3014825,
      }
    },

    artistDetail: {     // Data for user show page
      id: 1,
      name: "artist name",
      imageUrl: '...',
      bio: '...',
      tracks: [1, 3, 4, 9],   // Use this data to send an additional
      followers: 321            // ajax request for the relevant tracks
    },

    tracks: {     // for homepage, search page and artist page
      1: {
        id: 1,
        title: "song_name",
        artist: "artist_name",
        audioUrl: "...?",
        imageUrl: "..."
      },
      2: {
        id: 2,
        title: "other_song_name",
        artist: "artist_name",
        audioUrl: "...?",
        imageUrl: "..."
      }
    },

    trackDetail: {
      id: 1,
      title: "song_name",
      artist: "artist name",
      audioUrl: "...?",
      imageUrl: "...",
    },

    // Ajax request for track show page will return a payload including
      // all comments associated with track

    comments: {     // QUESTION: should I keep this an object for fast lookup OR
      1: {          //  make an array (so i can sort in Rails by `created_at`)
        id: 1,
        body: "comment body",
        createdAt: '...',
        author: {
          id: 2,
          name: 'name',
          imageUrl: '...'
        }
      },
      2: {
        id: 2,
        body: "comment body",
        createdAt: '...',
        author: {
          id: 3,
          name: 'other name',
          imageUrl: '...'
        }
      }
    },
  },

  session: {
    currentUser: {
      id: 2,
      email: "email@example.com",
      name: "User or Artist/Band Name",
      imageUrl: '...?',
      bio: '...',
      tracks: [1, 2, 4, 5, 7, 8],
      comments: [3, 6, 7],
      followers: 3014825,
      following: [1, 4, 6, 8, 9]
    }
  },

  ui: {
    currentSong: "...?",
    playing: true,
    loading: false
  },
};
```