# HTML
 * `GET /StaticPagesController#root`

# API Endpoints
  ### `USERS`
 * `GET /api/users` - returns the user information of liked playlists, liked albums, liked artists, and liked songs.
 * `POST /api/users` - sign up

  ### `SESSION`
 * `POST /api/session` - login
 * `DELETE /api/session` - logout

  ### `ALBUMS`
 * `GET /api/albums` - returns albums index
 * `GET /api/albums/:albumId` - returns info of a single album

  ### `PLAYLISTS`
 * `GET /api/playlists` - returns playlist index
 * `POST /api/playlists` - creates a new playlist
 * `PATCH /api/playlists/:playlistId` - updates playlist
 * `GET /api/playlists/:playlistId` - returns info of a single playlist

  ### `ARTISTS`
 * `GET /api/artists` - returns artists index
 * `GET /api/artists/:artistId` - returns info of a single artist

