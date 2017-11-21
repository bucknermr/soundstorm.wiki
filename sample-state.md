```
{
  entities: {
    artists: {
      1: {
        id: 1,
        name: "Kelly Chung",
        imageUrl: "...",
        trackCount: 4,
      },
      2: {
        id: 2,
        name: "Matthew Buckner",
        imageUrl: "...",
        trackCount: 12,
      }
    },

    artistDetail: {     // Data for artist show page
      id: 1,
      name: "artist name",
      imageUrl: '...',
      bio: '...',
      trackCount: 4,
    },

    tracks: {     // FOR: homepage, search page and artist page
      1: {          // in case of search or homepage, we will query for artists
        id: 1,      // matching artistId's in selected tracks SO we can link to
        title: "song_name",     //artist page ( + hover effect)
        playsCount: 12,
        commentCount: 3,
        audioUrl: "...",
        imageUrl: "...",
        artistId: 3,
      },
      2: {
        id: 2,
        title: "other_song_name",
        playCount: 12,
        commentCount: 17,
        audioUrl: "...?",
        imageUrl: "...",
        artistId: 1,
      }
    },

    trackDetail: {
      id: 1,
      title: "song_name",
      description: "song description",
      plays: 52,
      audioUrl: "...?",
      imageUrl: "...",
    },

    // request for track show page will return all comments associated
      // with track, along with artistDetail for the artist who owns the track
      // and all the artists who wrote those comments

    comments: {     // QUESTION: should I keep this an object for fast lookup OR
      1: {          //  make an array (so i can sort in Rails by `created_at`)
        id: 1,
        body: "comment body",
        createdAt: '...',
        authorId: 2           // points to an artist
      },
      2: {
        id: 2,
        body: "comment body",
        createdAt: '...',
        authorId: 3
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
    }
  },

  ui: {
    currentSong: "...?",
    playing: true,
    loading: false
  },

  errors: {
    sessionErrors: [],
    uploadErrors: []
  }
};
```