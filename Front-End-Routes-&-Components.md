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
    * HomeNav component
        * ProfileDiv component
    * HomeMain component
        * RecentlyPlayed component
            * MediaDiv component(s) representing recently played content

### 'SEARCH'
* `/search`
    * SearchNav component
        * SearchBar component ('Search for Artists, Songs, or Playlists')
        * ProfileDiv component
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
     
### 'YOUR LIBRARY'
* `/collection/tracks`
    * PlaylistHeader component
    * SongList component
        * SongDiv component(s) (these are the individual song 'children' of the SongList 'parent' component)

* `/collection/playlists`
    * LibraryNav component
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



### CONTENT TYPES

* `/playlist/id`  
    * PlaylistHeader component
    * SongList component
        * SongDiv component(s)


* `/track/id` (redirects to album/id)

* `/album/id`
    * AlbumHeader component
    * SongList component
        * SongDiv component(s)

* `/artist/id`  ("Overview")
    * ArtistHeader component
    * ArtistMain component
        * PopularSongs component
            * SongDiv component(s) (maximum of 5)
        * Albums component ('Albums' - actual albums comprised of more than one song)
        * Albums component ('Singles' - 'albums' with one song)

* `/artist/id/related`  ("Related Artists")
    * ArtistHeader component
    * ArtistMain component
        * RelatedArtists component
            * MediaDiv component(s) representing similar artists

* `/artist/id/about`  ("About")
    * ArtistHeader component
    * ArtistMain component
        * ArtistBio component

### ACCOUNT
* `/account/overview`
    * AccountOverview component

* `/account/profile`
    * EditProfile form component 

### SMALL COMPONENTS
* MediaDiv component (200px x 300px div representing a playable media type.  They appear in 'Home', 'Search', and 'Your Library')
* SongDiv component (subcomponent of SongList.  Represent individual songs that appear in albums, playlists, etc.)
* Like component (heart icon)


### BONUS
/browse/
/genre/
