Backend Routes

### html
- `GET / -` StaticPagesController#FrontendIndex`

### `users`
- `GET /api/users`, return users info
- `POST /api/users`, sign up a user
- `PATCH /api/users/:id`, update a user
- `DELETE /api/users/:id`, delete a user

### `session`
- `GET /api/session`
- `POST /api/session`
- `DELETE /api/session`

### `playlists`
- `GET /api/playlists`, returns particular playlist given x params
- `GET /api/playlists/:id`, returns a playlist 
- `POST /api/playlists`, create a playlist 
- `PATCH /api/playlists/:id`, edit a playlist
- `DELETE /api/playlists/:id`, remove a playlist

### `albums` 
- `GET /api/albums`, returns particular album given x params
- `GET /api/albums/:id`, returns an album 

### `songs`
- `GET /api/songs`, returns particular song given x params
- `GET /api/songs/:id`, returns a song

### `artists`
- `GET /api/artists`, returns particular artist given x params
- `GET /api/a/rtists:id`, returns a artist 

//thoughts, 
// playlists, songs, and artists can all be liked and unliked
// additionally artists can be followed and unfollowed 
// albums and songs can be downloaded and removed from downloads 