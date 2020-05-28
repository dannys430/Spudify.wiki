
**HTML**
***

* `GET / StaticPagesController#root`

**API Endpoints**
***

**USERS**
* GET     /users/id (show page for signed in user - 'spudify.com/')
- GET     /users    (via search only)
- POST    /users    (Sign Up - username is auto-generated as a unique SecureRandom hash.)
- PATCH   /users/id (Update Profile)
- DELETE  /users/id (Delete Profile)

--LIKES:  
  - GET     /users/id/likes/???   (retrieves the songs/playlists/albums that the user has liked)
  - POST    /users/id/likes/???   (create like)
  - DELETE  /users/id/likes/???   (delete like)

--FOLLOWS:
  - GET     /users/id/follows/??? (retrieves the artists that the user has followed)
  - POST    /users/id/follows/??? (creates follow)
  - DELETE  /users/id/follows/??? (deletes follow)

**SESSIONS**
- POST    /session  (Log In)
- DELETE  /session  (Log Out)

**PLAYLISTS**
- GET     /playlists/id   (playlist show page)
- POST    /playlists      (Create Playlist)
- PATCH   /playlists/id   (Update Playlist - add/remove songs, change playlist name/description)
- DELETE  /playlists/id   (Delete Playlist)

**ARTISTS**
- GET     /artists/id     (artist show page)

**ALBUMS**
- GET     /albums/id      (album show page)

**SONGS**
- GET     /songs/id       (retrieves song for playback)
