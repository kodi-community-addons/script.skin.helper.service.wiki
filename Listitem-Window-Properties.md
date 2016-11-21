****Window properties that provide (additional) info about the current focused listitem.****
Once a user focusses a listitem in a Kodi media container, these window properties will be filled by the script.

NOTE: The properties will be based on the original info of the Kodi listitem and are complemented by the online metadata scraper (if enabled!).
The original listitem's value will always take precendence over the scraper values. Exception: metadata provided by the PVR artwork scraper.


> > Usage: $INFO[Window(Home).Property(NAME-OF-PROPERTY)]


### Properties available for all media types
These properties are available for all media types (music, videos, pvr)

|SkinHelper.ListItem.Genres | All genres seperated by [CR] | |
|SkinHelper.ListItem.Genre.X | All genres of the current listitem. Start counting from 0 | |

|SkinHelper.ListItem.Art.ExtraFanArt | Extrafanart path for the listitem | SkinHelper.EnableExtraFanart |
|SkinHelper.ListItem.Art.ExtraFanArt.X | Extrafanart image X, Start counting from 0 | SkinHelper.EnableExtraFanart |






### Properties available for all video file items
These properties are available for playable videos only (musicvideos, movies, episodes)

| property | description | condition |
|:-------- | :---------- |:-------- |
|SkinHelper.ListItem.Subtitles | All subtitles seperated by / | |
|SkinHelper.ListItem.Subtitles.Count | Number of Subtitles | |
|SkinHelper.ListItem.Languages | All audio languages of the current listitem seperated by / | |
|SkinHelper.ListItem.Languages.Count | Will return the number of Languages | |
|SkinHelper.ListItem.Subtitles.X | Will return subtitle X of the current listitem. Start counting from 0 | |
|SkinHelper.ListItem.AudioStreams.Count | Will return the number of Audio streams | |
|SkinHelper.ListItem.AudioStreams.X | Will return the language-codec-channels of audiostream X for the current listitem. Start counting from 0 | |
|SkinHelper.ListItem.AudioStreams.X.Language | Will return the language of audiostream X for the current listitem. Start counting from 0 | |
|SkinHelper.ListItem.AudioStreams.X.AudioCodec | Will return the AudioCodec of audiostream X for the current listitem. Start counting from 0 | |
|SkinHelper.ListItem.AudioStreams.X.AudioChannels | Will return the AudioChannels of audiostream X for the current listitem. Start counting from 0 | |
|SkinHelper.ListItem.AllAudioStreams | Will return a formatted list of all audiostreams for the current listitem separated by / | |
|SkinHelper.ListItem.VideoHeight | Will return the height of the video stream for the current listitem | |
|SkinHelper.ListItem.VideoWidth | Will return the width of the video stream for the current listitem | |



### Properties available for all video items
These properties are available for all video items including PVR (if scraper enabled)
For tvshows, also at season and episode level.

| property | description | condition |
|:-------- | :---------- |:-------- |
|SkinHelper.ListItem.Year | Year of release | |
|SkinHelper.ListItem.Imdbnumber | IMDB number of the movie/tvshow | |
|SkinHelper.ListItem.Premiered | Premieredate or first aired date | |
|SkinHelper.ListItem.Premiered.formatted | Localized variation of premiere date | |
|SkinHelper.ListItem.MPAA | Mpaa rating ( as provided by kodi listitem or IMDB as fallback) | |
|SkinHelper.ListItem.Tagline | Tagline for the movie | |
|SkinHelper.ListItem.Duration | Formatted duration hours:minutes of total runtime | |
|SkinHelper.ListItem.Duration.Hours | Only the hours part of duration | |
|SkinHelper.ListItem.Duration.Minutes | Only the minutes part of duration | |
|SkinHelper.ListItem.Director | All directors seperated by / (kodi default) | |
|SkinHelper.ListItem.Directors | All directors seperated by [CR] | |
|SkinHelper.ListItem.Writer | All writers seperated by / (kodi default) | |
|SkinHelper.ListItem.Country | All production countries seperated by / (kodi default) | |
|SkinHelper.ListItem.Tags | Will return all Kodi tags for the selected movie, separated by / | |
|SkinHelper.ListItem.Tag | Will return all tags/keywords (on TMDB) for the selected movie or show, separated by / | |
|SkinHelper.ListItem.Awards | awards for the movie/tvshow | |
|SkinHelper.ListItem.BoxOffice | amount the movie made at box office | |
|SkinHelper.ListItem.DVDRelease | date of DVD release | |
|SkinHelper.ListItem.Status | Status of production (e.g. continuing for series) | |
|SkinHelper.ListItem.Studio | Studio/network | |
|SkinHelper.ListItem.Studios | Studios/networks, seperated by [CR] | |
|SkinHelper.ListItem.StudioLogo | Path to the studiologo | SkinHelper.StudioLogos.Path has valid path to logos |
|SkinHelper.ListItem.Rating | Rating as provided by the listitem or IMDB if listitem has no value | |
|SkinHelper.ListItem.Rating.IMDB | rating on IMDB | |
|SkinHelper.ListItem.Rating.percent.IMDB | rating on IMDB as percentage of 100 | |
|SkinHelper.ListItem.Rating.MC | rating on Metacritic | |
|SkinHelper.ListItem.Rating.TMDB | rating on TMDB | |
|SkinHelper.ListItem.Votes | No. of votes as provided by the listitem or IMDB if listitem has no value | |
|SkinHelper.ListItem.Votes.IMDB | No. of votes on IMDB | |
|SkinHelper.ListItem.Votes.TMDB | No. of votes on TMDB | |
|SkinHelper.ListItem.Popularity | Popularity index on TMDB | |
|SkinHelper.ListItem.RottenTomatoes.Rating | rotten tomatoes rating | |
|SkinHelper.ListItem.RottenTomatoes.Rating.Percent | rotten tomatoes rating as percentage of 100 | |
|SkinHelper.ListItem.RottenTomatoes.Meter | rotten tomatoes meter | |
|SkinHelper.ListItem.RottenTomatoes.Fresh | rotten tomatoes fresh count | |
|SkinHelper.ListItem.RottenTomatoes.Rotten | rotten tomatoes rotten count | |
|SkinHelper.ListItem.RottenTomatoes.Image | rotten tomatoes image description (e.g. certified) | |
|SkinHelper.ListItem.RottenTomatoes.Reviews | number of official reviews on Rotten tomatoes | |
|SkinHelper.ListItem.RottenTomatoes.Consensus | critic consensus from rotten tomatoes | |
|SkinHelper.ListItem.RottenTomatoes.UserMeter | rotten tomatoes user meter | |
|SkinHelper.ListItem.RottenTomatoes.UserRating | user rating from rotten tomatoes | |
|SkinHelper.ListItem.RottenTomatoes.UserRating.Percent | user rating from rotten tomatoes as percentage of 100 | |
|SkinHelper.ListItem.RottenTomatoes.UserReviews | No. of user reviews on rotten tomatoes | |
|SkinHelper.ListItem.RottenTomatoes.Url | url of the item on rotten tomatoes | |
|SkinHelper.ListItem.MetaCritic.Rating | rating from metacritic | |
|SkinHelper.ListItem.IMDB.Top250 | Position of the movie or tvshow in the IMDB Top250 | |
|SkinHelper.ListItem.Budget | budget spent to this movie in dollars (from tmdb)| |
|SkinHelper.ListItem.Budget.formatted | The budget formatted with commas to distunguish thousands| |
|SkinHelper.ListItem.Revenue | revenue for this movie in dollars (from tmdb | |
|SkinHelper.ListItem.Revenue.formatted | The Revenue formatted with commas to distunguish thousands| |### Window properties that provide additional info about the current focused listitem.
Usage: $INFO[Window(Home).Property(NAME-OF-PROPERTY)]


| property | description | available for | condition |
|:-------- | :---------- |:-------- | :---------- |
|SkinHelper.ListItem.Art.ExtraFanArt | Extrafanart path for the listitem | video, music, pvr | Skin.HasSetting(SkinHelper.EnableExtraFanart) |
|SkinHelper.ListItem.Art.ExtraFanArt.X | Extrafanart image X, Start counting from 0 | video, music, pvr | Skin.HasSetting(SkinHelper.EnableExtraFanart) |

|SkinHelper.ListItem.Duration | Formatted duration hours:minutes of total runtime |
|SkinHelper.ListItem.Duration.Hours | Only the hours part of duration |
|SkinHelper.ListItem.Duration.Minutes | Only the minutes part of duration |
|SkinHelper.ListItem.Genres | All genres seperated by [CR] |
|SkinHelper.ListItem.Genre.X | All genres of the current listitem. Start counting from 0|
|SkinHelper.ListItem.Directors | All directors seperated by [CR] |
|SkinHelper.ListItem.Subtitles | All subtitles seperated by / |
|SkinHelper.ListItem.Subtitles.Count | Number of Subtitles |
|SkinHelper.ListItem.Languages | All audio languages of the current listitem seperated by / |
|SkinHelper.ListItem.Languages.Count | Will return the number of Languages |
|SkinHelper.ListItem.Subtitles.X | Will return subtitle X of the current listitem. Start counting from 0 |
|SkinHelper.ListItem.AudioStreams.Count | Will return the number of Audio streams |
|SkinHelper.ListItem.AudioStreams.X | Will return the language-codec-channels of audiostream X for the current listitem. Start counting from 0 |
|SkinHelper.ListItem.AudioStreams.X.Language | Will return the language of audiostream X for the current listitem. Start counting from 0 |
|SkinHelper.ListItem.AudioStreams.X.AudioCodec | Will return the AudioCodec of audiostream X for the current listitem. Start counting from 0 |
|SkinHelper.ListItem.AudioStreams.X.AudioChannels | Will return the AudioChannels of audiostream X for the current listitem. Start counting from 0 |
|SkinHelper.ListItem.AllAudioStreams | Will return a formatted list of all audiostreams for the current listitem separated by / |
|SkinHelper.ListItem.VideoHeight | Will return the height of the video stream for the current listitem |
|SkinHelper.ListItem.VideoWidth | Will return the width of the video stream for the current listitem |
|SkinHelper.ListItem.Tags | Will return all tags for the selected movie, separated by / |
|SkinHelper.ListItem.RottenTomatoesRating | rotten tomatoes rating |
|SkinHelper.ListItem.RottenTomatoesMeter | rotten tomatoes meter |
|SkinHelper.ListItem.RottenTomatoesFresh | rotten tomatoes fresh count |
|SkinHelper.ListItem.RottenTomatoesRotten | rotten tomatoes rotten count |
|SkinHelper.ListItem.RottenTomatoesImage | rotten tomatoes image description (e.g. certified |
|SkinHelper.ListItem.RottenTomatoesReviews | number of official reviews on Rotten tomatoes |
|SkinHelper.ListItem.RottenTomatoesConsensus | critic consensus from rotten tomatoes |
|SkinHelper.ListItem.RottenTomatoesAudienceMeter | rotten tomatoes user meter |
|SkinHelper.ListItem.RottenTomatoesAudienceRating | user rating from rotten tomatoes |
|SkinHelper.ListItem.RottenTomatoesAudienceReviews | No. of user reviews on rotten tomatoes |
|SkinHelper.ListItem.RottenTomatoesAwards | awards for the movie |
|SkinHelper.ListItem.RottenTomatoesBoxOffice | amount the film made at box office |
|SkinHelper.ListItem.RottenTomatoesDVDRelease | date of DVD release |
|SkinHelper.MetaCritic.Rating | rating from metacritic |
|SkinHelper.IMDB.Rating | rating on IMDB |
|SkinHelper.IMDB.Rating.Percent | rating on IMDB as percentage |
|SkinHelper.IMDB.Votes | No. of votes for rating on IMDB |
|SkinHelper.IMDB.MPAA | MPAA rating on IMDB |
|SkinHelper.IMDB.Runtime | Runtime on IMDB |
|SkinHelper.IMDB.Top250 | Position of the movie or tvshow in the IMDB Top250 |
|SkinHelper.TMDB.Budget | budget spent to this movie in dollars (from tmdb)|
|SkinHelper.TMDB.Budget.mln | budget spent to this movie in millions of dollars|
|SkinHelper.TMDB.Budget.formatted | Same as Budget.mln but formatted as $ 123 mln.|
|SkinHelper.TMDB.Revenue | revenue for this movie in dollars (from tmdb |
|SkinHelper.TMDB.Revenue.mln | Revenue for this movie in millions of dollars|
|SkinHelper.TMDB.Revenue.formatted | Same as Revenue.mln but formatted as $ 123 mln.|
|SkinHelper.TMDB.Tagline | tagline for this movie (from tmdb |
|SkinHelper.TMDB.Homepage | homepage for this movie (from tmdb |
|SkinHelper.TMDB.Status | status for this movie, e.g. released (from tmdb |
|SkinHelper.TMDB.Popularity | popularity for this movie (from tmdb |