Component Hierarchy:
* Root
    * App
        * Nav
        * (main component)
        * Footer (media bar)


**BEFORE SIGN UP / LOG IN**

`/home`
- Nav component (Spudify logo, Github, Sign up, Log In, Log Out)
- Spudify Premium ad component (**bonus** link to 'Get Premium') 
- Spudify Free ad component (link to 'Sign Up')
- Footer component (**bonus** misc. links, socials)

`/signup`
- Sign up form component

`/login`
- Login form component


**AFTER SIGN UP / LOG IN**

### 'HOME'
* `/` (user show page - renders nav component, main component, and mediabar component)
    * RecentlyPlayed component

### 'SEARCH'
* '/search'
    * SearchBar component
    * RecentlySearched component

### 'YOUR LIBRARY'
* '/collection/tracks'
    * PlaylistHeader component
    * SongList component

* '/collection/playlists'
    - (div linked to `/collection/tracks`)
    * LibraryHeader component
    * LikedPlaylists component

* '/collection/artists'
    * LibraryHeader component
    * FollowedArtists component

* '/collection/albums'
    * LibraryHeader component
    * LikedAlbums component

* (main component)
    * recently-played component (all content types)   - `/`
    * recently-searched component (all content types)

### 'SEARCH'
`/search/`  (filter playlists, artists, albums, songs and users)
renders search bar component, and search results component

### 'YOUR LIBRARY'
`/collection/playlists` (liked playlists)
renders liked playlists component

`/collection/tracks`    (liked songs)
renders liked songs component

`/collection/albums`    (liked albums)
renders liked albums component

`/collection/artists`   (followed artists)
renders followed artists component

`/collection/podcasts`  (**bonus** followed podcasts)
renders followed podcasts component


### CONTENT TYPES

`/playlist/id`  
renders playlist-header component and song-list component

`/track/id` (redirects to album/id)

`/album/id`
renders album-header component and song-list component

`/artist/id`  (Overview - "Popular Songs (5), Albums, Singles & EPs")
renders artist-header component and artist-overview subcomponent

`/artist/id/related`  (Related Artists)
renders artist-header component and related-artists subcomponent

`/artist/id/about`  (About - "Biography")
renders artist-header component and artist-bio subcomponent



### ACCOUNT
`/account/overview` (renders 'Account Overview' component for signed-in user.
`/account/profile`  (renders 'Edit Profile' form component, enabling user to update account details)

### BONUS
/browse/
/genre/
