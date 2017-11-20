```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "KellyChung",
        imageUrl: "...",
        tracks: [3, 6, 9],
        comments: [1, 4],
        followers: 3,
        following: [5, 3, 2, 7]
      },
      2: {
        id: 2,
        username: "MatthewBuckner",
        imageUrl: "...",
        tracks: [1, 2, 4, 5, 7, 8],
        comments: [3, 6, 7],
        followers: 3014825,
        following: [1, 4, 6, 8, 9]
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "song_name",
        userId: 1,                 // Unsure about duplicating info here; do I need
        audioUrl: "...?",             // to keep user info here?
        album: "album_name",
        imageUrl: "..."
      },
      2: {
        id: 2,
        title: "other_song_name",
        userId: 2,
        audioUrl: "...?",
        album: "other_album_name",
        imageUrl: "..."
      }
    }
    comments: {
      1: {
        id: 1,
        userId: 1,
        trackId: 3,
        body: "comment body",
      },
      2: {
        id: 2,
        userId: 2,
        trackId: 5,
        body: "comment body",
      }
    }
  },

  ui: {
    currentSong: "...?",
    playing: true/false?,
    loading: true/false?,
    '...?',
  },

  session: {
    currentUser: {                  // Should this just be a userId?
      id: 2,
      username: "MatthewBuckner",
      imageUrl: "...",
      tracks: [1, 2, 4, 5, 7, 8],
      followers: 3014825,
      following: [1, 4, 6, 8, 9]
    }
  }
};
```