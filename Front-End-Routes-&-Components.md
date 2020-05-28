Component Hierarchy:
* Root
    * App
        * Nav
        * (main component)
        * Footer (media bar)


**BEFORE SIGN UP / LOG IN**

`/home`
- Nav component (Spudify logo, Github, Sign up, Log In, Log Out)
- SpudifyPremium ad component (**bonus** link to 'Get Premium') 
- SpudifyFree ad component (link to 'Sign Up')
- Footer component (**bonus** misc. links, socials)

`/signup`
- SignUp form component

`/login`
- Login form component


**AFTER SIGN UP / LOG IN**

### 'HOME'
* `/` (user show page - renders nav component, main component, and mediabar component)
    * RecentlyPlayed component

### 'SEARCH'
* `/search`
    * SearchBar component
    * RecentlySearched component (only displays if search field is empty)
    * SearchResults component (only displays if search field is NOT empty)
 
### 'YOUR LIBRARY'
* `/collection/tracks`
    * PlaylistHeader component
    * SongList component

* `/collection/playlists`
    * LibraryHeader component
    * LikedPlaylists component

* `/collection/artists`
    * LibraryHeader component
    * FollowedArtists component

* `/collection/albums`
    * LibraryHeader component
    * LikedAlbums component


### CONTENT TYPES

* `/playlist/id`  
    * PlaylistHeader component
    * SongList component

* `/track/id` (redirects to album/id)

* `/album/id`
    * AlbumHeader component
    * SongList component

* `/artist/id`  ("Overview")
    * ArtistHeader component
        * PopularSongs component
        * Albums component
        * Singles component

* `/artist/id/related`  ("Related Artists")
    * ArtistHeader component
        * RelatedArtists component

* `/artist/id/about`  ("About")
    * ArtistHeader component
        * ArtistBio component

### ACCOUNT
* `/account/overview`
    * AccountOverview component

* `/account/profile`
    * EditProfile form component 

### SUB COMPONENTS
* SongComponent (individual songs that appear in albums, playlists, etc.)

### BONUS
/browse/
/genre/
