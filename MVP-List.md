Spudify is a Spotify clone that allows users to play music, create playlists of their favorite tracks, and enjoy a social listening experience.

1. Hosting on Heroku (5/26/2020)

2. User Auth Pattern (5/27 - 5/28)
* Visitors may search content (songs, artists, albums, playlists)
* Ensure signed in for playing content
* Add appropriate db constraints and model level validations, and indices to make querying less expensive
* Set up user auth pattern (FIGVAPER, CELLL)

3. Playlist CRUD (5/29 - 5/30)
* Users may create and delete their playlists
* Users may add and remove songs from their playlists
* Users may like songs and playlists (make likeable polymorphic table)
* Users may follow/unfollow artists

5. Playback (5/31 - 6/1)
* Integrate audio element in footer with play/pause, prev/next functionality
* Integrate keyboard event handling for playback 
* Hide/show album art, expanding vertically into left nav
* Playback remains uninterrupted as user navigates app

4. Search (6/2 - 6/3)
* Using React transition group, filter songs, artists, albums, and playlists in real time
* Play functionality for content divs in search section
* Asynchronous API calls prevent blocking and allow for seamless UX

6. Social (6/4 - 6/5)
* Users may follow/unfollow artists
* Artist page features bio, related artists, and top 5 songs 
* Users can set their playlists to public or private
* Users can like/unlike songs

7. Production README (6/6)


