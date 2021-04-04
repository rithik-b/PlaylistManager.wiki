_Affects: [PlaylistSongs](https://github.com/rithik-b/PlaylistManager/wiki/PlaylistSong)_<br />
_Type: List_<br />
_Parent Key: None_<br />
***
The `"difficulties"` key has a list of suggested difficulties for a song from the author of the playlist. These difficulties will be highlighted ingame for the players to see. Each member of the list contains a difficulty `"name"` as well as a `"characteristic"`. These values are the same as the ones returned by the BeatSaver API and are **NOT** case sensitive (so even if the case doesn’t match that is ok). If a difficulty is not found in the map, the closest difficulty will be highlighted instead so please be careful. Below are a list of valid names and characteristics.

**Valid Names**
- easy
- normal
- hard
- expert
- expertPlus

**Valid Characteristics**
- Standard
- OneSaber
- NoArrows
- 360Degree
- 90Degree
- Lawless
***
## Example
<pre><code class="json">"difficulties":[
   {
      "characteristic":"Standard",
      "name":"normal"
   },
   {
      "characteristic":"Standard",
      "name":"expertPlus"
   }
]</code></pre>

![Highlighted Difficulties. The difficulties are shown with yellow text and they turn green when the player selects it.](https://github.com/rithik-b/PlaylistManager/blob/master/img/difficulty.png?raw=true)