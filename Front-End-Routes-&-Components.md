Component Hierarchy:
* Root
    * App
        * Left Nav ('Home, Search, Your Library, Create Playlist, Liked Songs, list of user playlists')
        * MAIN COMPONENT
        * Footer (media bar)
***

# BEFORE SIGN UP / LOG IN

* `/home`
    * Nav component (Spudify logo, Github, Sign up, Log In, Log Out)
    * SpudifyPremium ad component (**bonus** link to 'Get Premium') 
    * SpudifyFree ad component (link to 'Sign Up')
    * Footer component (**bonus** misc. links, socials)

* `/signup`
    * SignUp form component

* `/login`
    * Login form component

***

# AFTER SIGN UP / LOG IN

## MAIN COMPONENT...

### small components key:
* MediaNav component (nav bar with play button)
* MediaDiv component (approx. 150px x 250px playable media divs for all content types
* SongDiv component (approx. 700px x 50px playable song divs with song info, like name, artist name, duration)

***

### 'Home'
* `/` (user show page - renders nav component, main component, and mediabar component)
    * HomeNav component
    * HomeMain component
        * RecentlyPlayed component
            * MediaDiv component(s) representing recently played content

### 'Search'
* `/search`
    * SearchNav component ('Search for Artists, Songs, or Playlists')
    * SearchMain
        * RecentlySearched component (only displays if search field is empty and recent searches exist)
            * MediaDiv component(s) representing recently searched songs, artists, albums, or playlists
        * SearchResults component (only displays if search field is NOT empty)
            * SearchSongs component
                * MediaDiv component(s) representing searched songs  
            * SearchArtists component
                * MediaDiv component(s) representing searched artists 
            * SearchAlbums component
                * MediaDiv component(s) representing searched albums  
            * SearchPlaylists component
                * MediaDiv component(s) representing searched playlists  
     
### 'Your Library'
* `/collection/tracks` (this is just a PLAYLIST with all user's liked songs)
    * MediaNav component (nav bar with play button)
    * PlaylistHeader component
    * SongList component
        * SongDiv component(s) (these are the playable song 'children' of the SongList 'parent' component)

* `/collection/playlists`
    * LibraryNav component ('Liked Songs, Playlists, Artists, Albums' buttons)
    * LibraryPlaylists component
        * MediaDiv component(s) representing liked playlists

* `/collection/artists`
    * LibraryNav component
    * LibraryArtists component
        * MediaDiv component(s) representing followed artists

* `/collection/albums`
    * LibraryNav component
    * LibraryAlbums component
        * MediaDiv component(s) representing liked albums


### 'Playlist, Track, Album, Artist'

* `/playlist/id`  
    * MediaNav component (nav bar with play button)
    * PlaylistHeader component
    * SongList component
        * SongDiv component(s)

* `/track/id` (redirects to album/id)

* `/album/id`
    * MediaNav component
    * AlbumHeader component
    * SongList component
        * SongDiv component(s)

* `/artist/id`  ("Overview")
    * MediaNav component
    * ArtistHeader component
    * ArtistMain component
        * PopularSongs component
            * SongDiv component(s) (maximum of 5)
        * ArtistAlbums component ('Albums' - actual albums comprised of more than one song)
            * MediaDiv component(s) representing artist's albums
        * ArtistAlbums component ('Singles' - 'albums' with one song)
            * MediaDiv component(s) representing artist's singles

* `/artist/id/related`  ("Related Artists")
    * MediaNav component
    * ArtistHeader component
    * ArtistMain component
        * RelatedArtists component
            * MediaDiv component(s) representing similar artists

* `/artist/id/about`  ("About")
    * MediaNav component
    * ArtistHeader component
    * ArtistMain component
        * ArtistBio component

### Account
* `/account/overview`
    * AccountOverview component

* `/account/profile`
    * EditProfile form component 

### Bonus
* `/browse`
* `/genre`
