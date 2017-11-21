```
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "Kelly Chung",
        imageUrl: "...",
        trackCount: 4,
        followers: 3
      },
      2: {
        id: 2,
        name: "Matthew Buckner",
        imageUrl: "...",
        trackCount: 12,
        followers: 3014825,
      }
    },

    artistDetail: {     // Data for user show page
      id: 1,
      name: "artist name",
      imageUrl: '...',
      bio: '...',
      trackCount: 4,
      followers: 321
    },

    tracks: {     // for homepage, search page and artist page
      1: {
        id: 1,
        title: "song_name",
        plays: 12,
        audioUrl: "...",
        imageUrl: "...",
        artistId: 3,               // adding this info so that we can link
        artistName: "artist name",   //  directly to the artist show page
      },
      2: {
        id: 2,
        title: "other_song_name",
        plays: 12,
        audioUrl: "...?",
        imageUrl: "...",
        artistId: 1,
        artistname: "other artist name"
      }
    },

    trackDetail: {
      id: 1,
      title: "song_name",
      description: "song description",
      plays: 52,
      audioUrl: "...?",
      imageUrl: "...",
      artistName: "artist name",
      artistId: 2,
    },

    // request for track show page will return all comments associated
      // with track, along with artistDetail for the artist who owns the track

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
      trackCount: 6,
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