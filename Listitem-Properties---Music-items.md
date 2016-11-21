#### Music library window properties
Some additional window properties that can be used in the music library.
The artwork is detected in the music paths automatically. Also in the addon settings for the skinhelper metadata module, you can enable a scraper for music artwork.
Properties will also work for any addons providing music (if scraper enabled).

**NOTE:**

The music library properties are only filled if the feature is enabled:

**Skin.SetBool(SkinHelper.EnableMusicArt)**

| property 			| description |
| :----------------------------	| :----------- |
| SkinHelper.ListItem.Art.Banner | Will return the Artist's banner image for the current selected item in the list. |
| SkinHelper.ListItem.Art.FanArt | Will return the Artist's fanart image for the current selected item in the list. |
| SkinHelper.ListItem.Art.ClearLogo | Will return the Artist's logo image for the current selected item in the list. |
| SkinHelper.ListItem.Art.DiscArt | Will return the Album's cd art image for the current selected item in the list. |
| SkinHelper.ListItem.Art.ExtraFanArt | Will return the ExtraFanArt path (if exists for the current selected item in the list, to be used in a multiimage control. |
| SkinHelper.ListItem.Art.Thumb | Returns the album thumb image if exist, fallback to artist image |
| SkinHelper.ListItem.Plot | Returns the album's description or if empty the artist info. Can be used at both album- and songlevel.  |
| SkinHelper.ListItem.TrackList | Returns all tracks (in the library for the selected album or artist, separated by [CR] in the format tracknumber - title  |
| SkinHelper.ListItem.TrackList.Formatted | Same as Tracklist, but prefixed with a • character|
| SkinHelper.ListItem.TrackListWithDuration | Returns all tracks (in the library for the selected album or artist, separated by [CR] in the format tracknumber - title - duration  |
| SkinHelper.ListItem.Albums | Returns all albums (in the library for the selected artist, separated by [CR] |
| SkinHelper.ListItem.Albums.Formatted | Same as Albums, but prefixed with a • character|
| SkinHelper.ListItem.SongCount | Returns the number of songs for the selected artist or album |
| SkinHelper.ListItem.AlbumCount | Returns the number of albums for the selected artist |
| SkinHelper.ListItem.AlbumsArtistCount | Returns the number of albums (without compilations for the selected artist |
| SkinHelper.ListItem.AlbumsArtist | Returns the albums (without compilations for the selected artist |
| SkinHelper.ListItem.AlbumsCompilationsCount | Returns the number of compilation albums the artist appears on for the selected artist |
| SkinHelper.ListItem.AlbumsCompilations | Returns the compilation albums the artist appears on for the selected artist |

