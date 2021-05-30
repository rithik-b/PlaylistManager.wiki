_Affects: [PlaylistSongs](https://github.com/rithik-b/PlaylistManager/wiki/PlaylistSong)_<br />
_Type: String_<br />
_Parent Key: [CustomData](https://github.com/rithik-b/PlaylistManager/wiki/CustomData)_<br />
***
The `"customArchiveURL"` key contains an alternate mirror download link to a playlist song. When downloading songs using PlaylistManager, users can choose to use this link. The song itself must be in a zip file with all files in the root of the zip. Make sure to also provide the hash of the song or there won't be any way to identify the song.

***
## Example
`"customArchiveURL": "https://cdn.discordapp.com/attachments/647295888246571010/826460051724042291/Stand_Proud_Jojo_OP_3.zip"`
