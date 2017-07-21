Interested API's: LastFM, Spotify, Youtube

Problem statement: This website application seeks to allow users to network, share music, create playlists, and view each other's favorites, playlists, recently listened to, and preferences. 

Implementing Spotify, Youtube, or LastFM, the site will feature a standard networking-platform, where users can add friends. They can then search music using the API to generate results and view/listen to each, adding tracks to their favorites. Their playlists can then be accessible to friends. Artists can also upload new music through their site (if youtube) and be followed by users to promote their music.

Potential domain objects:
    - playlists: contains songs, playlists interact with a music player that reflects the song chosen from it.
    - songs: are played by music players, can be added to play lists.
    - friends list: contains list of people the user is friends with, shows playlists of friends.
    - albums: consists of songs, consists of artists

Potential human users:
    - normal account, typical user: seeks to listen to music, find social connections, and share music
          - Can friend and view other user playlists.
          - Can follow artists and listen to their music.
          - Interacts with music player to choose what song they want to listen to, is able to view playlists.
    - artist: seeks to post and promote their own music, listen to music, and find social connections
          - Can friend and view friend's playlists. 
          - Can follow other artists and listen to their music.
          - Interacts with a UI to upload music, can view users by searching to add and friend, and listen to 
            music.
    - moderator: a pseudo-admin account (cannot alter other moderators) but regulates artist uploads. Can also 
            user as a social platform and listen to music.
          - Can friend and view other user playlists.
          - Can remove artist uploads.
          - Interacts with a UI on videos (only visible for moderators) that can remove the video, listen to 
            music, and follow artists.