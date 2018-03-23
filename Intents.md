You can send an Intent to SeriesGuide to view a show or an episode.

Note: These values can be found in the [Intents.java file](https://github.com/UweTrottmann/SeriesGuide/blob/dev/api/src/main/java/com/battlelancer/seriesguide/api/Intents.java).

## Intent to view a show
| Intent | Value                                                                   |
| ------ | ----------------------------------------------------------------------- |
| Action | `com.battlelancer.seriesguide.api.action.VIEW_SHOW`                     |
| Extra  | Key: `show_tvdbid` Value: `123456` (replace with the show's TheTVDB ID) |

When used with Tasker, the extra is specified as `show_tvdbid:123456`.

## Intent to view an episode

| Intent | Value                                                                         |
| ------ | ----------------------------------------------------------------------------- |
| Action | `com.battlelancer.seriesguide.api.action.VIEW_EPISODE`                        |
| Extra  | Key: `show_tvdbid` Value: `123456` (replace with the show's TheTVDB ID)       |
| Extra  | Key: `episode_tvdbid` Value: `123456` (replace with the episode's TheTVDB ID) |

When used with Tasker, the extras are specified as `show_tvdbid:123456` and `episode_tvdbid:123456`.