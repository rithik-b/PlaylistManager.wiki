**Playlist** refers to the root of the file (i.e. any keys that affect the playlist and don't have another key as a parent would have their key at the root of the file). The playlist has some keys that are used to define its properties and they are listed below.

# Title (REQUIRED)
_Type: String_<br />
The `"playlistTitle"` key contains the name of the playlist. This key is **required** and will be used to display the title of the playlist ingame as well as draw a cover image if one doesn't exist.
## Example
`"playlistTitle":"Tech Maps"`
# Author
_Type: String_<br />
The `"playlistAuthor"` key contains the name of the author of the playlist. 
## Example
`"playlistAuthor":"PixelBoom"`
# Description
_Type: String_<br />
The `"playlistDescription"` key contains any additional information the author of the playlist wants to provide.
## Example
`"playlistDescription":"This is a playlist of my favourite tech maps."`
# Cover Image
_Type: String_<br />
The `"image"` key contains the cover image for the playlist encoded in a base64 string.
## Example
`"image":"data:image/jpeg;base64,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"`
# Songs
_Type: List_<br />
The `"songs"` key contains a list of [PlaylistSongs](https://github.com/rithik-b/PlaylistManager/wiki/PlaylistSong).

![Playlist Details](https://github.com/rithik-b/PlaylistManager/blob/master/img/details.png?raw=true)