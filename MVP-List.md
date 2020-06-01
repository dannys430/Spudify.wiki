Spudify is a Spotify clone that allows users to play music, create playlists of their favorite tracks, and enjoy a social listening experience.

1. Hosting on Heroku (6/1/2020)

2. User Auth Pattern (6/1 - 6/2)
* Implement user authentication pattern
* Allow visitors to sign-up, sign-in, and sign-out
* Limit UI functionality depending on signed-in status

3. Playlist CRUD (6/3 - 6/4)
* Create Song and Artist models + seeds.
* Users may create and delete their playlists
* Users may add and remove songs from their playlists

4. Playback (6/5 - 6/6)
* Ensure signed in for playing content
* Integrate audio element in footer with play/pause, prev/next functionality
* Integrate keyboard event handling for playback 
* Hide/show album art, expanding vertically into left nav
* Playback remains uninterrupted as user navigates app

5. Search (6/7 - 6/8)
* Users may search content (songs, artists, albums, playlists)
* Using React transition group, filter songs, artists, albums, and playlists in real time
* Play functionality for content divs in search section
* Asynchronous API calls prevent blocking and allow for seamless UX

6. Social (6/9 - 6/10)
* Users may follow/unfollow artists
* Artist page features bio, related artists, and top 5 songs 
* Users can set their playlists to public or private
* Users can like/unlike songs

7. Production README (6/11)


