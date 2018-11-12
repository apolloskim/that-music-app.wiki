# Frontend Routes

Our components are organized as follows:

`Root`
* `App`
  * `NavBar`
  * `(main component goes here)`
  * `Footer`


The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/browse/featured`
  * `PlaylistIndex`
  * `PlaylistIndexItem`
* `/browse/genres`
  * `GenreIndex`
  * `GenreIndexItem`
* `/browse/artists`
  * `ArtistIndex`
  * `ArtistIndexItem`
* `/collection/playlists`
  * `PlaylistLiked`
  * `PlaylistLikedItem`
* `/collection/albums`
  * `AlbumLiked`
  * `AlbumLikedItem`
* `/collection/artists`
  * `ArtistLiked`
  * `ArtistLikedItem`
* `/collection/tracks`
  * `TrackLiked`
  * `TrackLikedItem`

  (Anytime within collection, a user can access the "Create Playlist" form via a button)
   * `PlaylistForm`

* `/playlists/:playlistId`
  * `PlaylistShow`
* `/artists/:artistId`
  * `ArtistShow`
* `/albums/:albumId`
  * `AlbumShow`
* `/artists/:artistId`
  * `ArtistShow`

