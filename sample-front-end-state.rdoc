NOTE: 
- this sample front end state is based on this sample scenario: https://ibb.co/kqBSRqz
- duration is represented in seconds.

{
  entities: {
    users: {
      17: {
        id: 17,
        username: 'dannys430',
        name: 'Danny Singer',
        photoUrl: 'example.com'
        authoredPlaylistIds: [],
        likedSongIds: [151, 152],
        likedAlbumIds: [69],
        likedPlaylistIds: [],
        followedArtistIds: [42],
        followerIds: []
      }
    },
    artists: {
      42: {
        id: 42,
        name: 'Mariah Carey',
        photoUrl: 'example.com',
        bio: 'lorem ipsum'
        albumIds: [69]
        plays: 12,406,525, **(total monthly song play count among all users)**
        follows: 2,128,005 ((*(2,128,005 users follow this artist)*))
      }
    },
    albums: {
      69: {
        id: 69,
        name: 'Memoirs of an imperfect Angel',
        year: 2008,
        duration: 4320,
        explicit: false,
        photoUrl: 'example.com',
        artistId: 42,
        likes: 528 ((*(528 users like this album)*))
      }
    },
    songs: {
      150: {
        id: 150,
        songName: "Betcha Gon' Know",
        year: 2008,
        duration: 240,
        explicit: false,
        albumId: 69,
        audioUrl: 'example.com'
      },
      151: {
        id: 151,
        songName: 'Obsessed',
        year: 2008,
        duration: 242,
        explicit: false,
        albumId: 69,
        audioUrl: 'example.com'
      },
      152: {
        id: 152,
        songName: 'H.A.T.E.U.',
        year: 2008,
        duration: 267,
        explicit: false,
        albumId: 69,
        audioUrl: 'example.com'
      },
      153: {
        id: 153,
        songName: 'Candy Bling',
        year: 2008,
        duration: 243,
        explicit: false,
        albumId: 69,
        audioUrl: 'example.com'
      }
    },
    ui: {
      loading: true/false,
      audioUrl: 'example.com',
      playing: true/false
    },
    errors: {
      login: ['Incorrect username or password'],
      search: ['Must be signed in to play content']
    },
    session: {currentUserId: 17}
  }
}