_Affects: [Playlists](https://github.com/rithik-b/PlaylistManager/wiki/Playlist), [PlaylistSongs](https://github.com/rithik-b/PlaylistManager/wiki/PlaylistSong)_<br />
_Type: Dictionary_<br />
_Parent Key: None_<br />
***
The `"customData"` key contains a dictionary of all CustomData. This can be anything arbitrary that you as the Playlist Author wants to add (and if another mod or program will read to use). Any key in this wiki that has the parent key of CustomData can be added to this dictionary (BeatSaberPlaylistsLib would automatically move it to this dictionary otherwise). It is good practice to put CustomData keys inside this dictionary but isn't absolutely necessary, however avoid putting anything that isn't CustomData into this key or else it won't be read by PlaylistManager (like difficulties).
***
## Example
<pre><code class="json"> "customData": {
    "AllowDuplicates": false,
    "syncURL": "http://somewebsite.com/playlist.bplist"
  } </code></pre>