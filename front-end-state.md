`{
  entities: {
    users: {
      17: {
        id: 17,
        username: 'dannys430',
        name: 'Danny Singer',
        playedSongIds: [150, 151, 152, 153],
        playedAlbumIds: [69],
        likedSongIds: [151, 152],
        likedAlbumIds: [],
        followedArtistIds: [42]
      }
    },
    artists: {
      42: {
        id: 42,
        artist_name: 'Mariah Carey',
        writtenSongsIds: [150, 151, 152, 153],
        followerIds: [42]
      }
    },
    albums: {
      69: {
        id: 69,
        album_name: 'Memoirs of an imperfect Angel',
        year: 2008,
        duration: 4320,
        explicit: false,
        albumPhotoUrl: 'http://spudify.com/images/albums/69',
        artist_id: 42,
        albumPlayerIds: [17],
        albumLikerIds: [69]
      }
    },
    songs: {
      150: {
        id: 150,
        song_name: "Betcha Gon' Know",
        year: 2008,
        duration: 240,
        explicit: false,
        album_id: 69,
        songPlayerIds: [17]
      },
      151: {
        id: 151,
        song_name: 'Obsessed',
        year: 2008,
        duration: 242,
        explicit: false,
        album_id: 69,
        songLikerIds: [17],
        songPlayerIds: [17]
      },
      152: {
        id: 152,
        song_name: 'H.A.T.E.U.',
        year: 2008,
        duration: 267,
        explicit: false,
        album_id: 69,
        songLikerIds: [17],
        songPlayerIds: [17]
      },
      153: {
        id: 153,
        song_name: 'Candy Bling',
        year: 2008,
        duration: 243,
        explicit: false,
        album_id: 69,
        songPlayerIds: [17]
      }
    },
    ui: {loading: true/false},
    errors: {
      login: ['Incorrect username or password'],
      search: ['Must be signed in to play content']
    },
    session: {currentUserId: 17}
  }
}`