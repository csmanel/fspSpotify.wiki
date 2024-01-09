```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'colesUsername',
        email: 'cole@colesemail.com',
        birthDate: '05-31-1999',
        gender: 'could not care',
        playlists: [1..1000000000],
        likedPlaylists: [200],
        likedArtists: [200],
        likedSongs: [200],
        followedArtists: [2039],
        followedUsers: [12039]
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'coles big playlist',
        description: 'such a great description for a playlist',
        creator: 'cole',
        imageLink: 'playlist/madeUpByCole',
        isPublic: true,
        trackName: 'song one',
        albumName: 'album one',
        dateAdded: 'today',
        trackLength: '1:44',
      }
    },
    albums: {
      1: {
        id: 1,
        name: 'my first album!!!!',
        imageLink: 'album/MadeByMe',
        title: 'track one',
        plays: 4,000,000,
        songDuration: 10:21,
        artistName: 'cole' (maybe this should be artist id?),
        releaseDate: 1972,
        trackLength: '45 minutes',
        trackNumber: '14 songs',
        recordLabel: 'coles big company!',
      }
    },
    songs: {
      1: {
        id: 1,
        name: 'song one',
        duration: 12:21,
        albumId: 1,
        artistId: 1,
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'coles',
        bannerImg: 'bigimg',
        verified: true,
        popularSongs: [1..1232],
        albums: [1..234],
        about: 'lorem ipsulumsdfh about the artist',
        followers: 123,089,109,238
      }
    },
  },
  session: {},
  ui: {},
  errors: {},
}
```