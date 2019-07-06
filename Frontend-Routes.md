
# Component Hierarchy


<ul>
  <li>Root</li>
  <ul>
    <li>App</li>
    <ul>
      <li>Sessions</li>
      <li>Side Nav Bar</li>
      <li>Main Content</li>
      <li>Now Playing Bar</li>
   </ul>
 </ul>
</ul>

***

#  Frontend Routes

## Sessions

| Route    | Components |
|-----------------|-----------|
| ```/```             | ```Splash```   |
| ```/signup```        | ``` SessionForm```    |
| ```/login```         |  ``` SessionForm```    |

##  Main Content :: Users

| Route    | Components |
|-----------------|-----------|
| ```/users/:userId``` | ```Profile```   |


##  Main Content :: Browse

| Route    | Components |
|-----------------|-----------|
| ```/browse/featured``` | ```FeaturedIndex```, ```FeaturedIndexItem```   |
| ```/browse/podcasts``` | ```PodcastsIndex```, ```PodcastsIndexItem```   |
| ```/browse/charts``` | ```ChartsIndex```, ```ChartsIndexItem```   |
| ```/browse/newreleases``` | ```NewReleasesIndex```, ```NewReleasesIndexItem```   |
| ```/browse/discover``` | ```DiscoverIndex```, ```DiscoverIndexItem```   |
| ```/browse/genres``` | ```GenreIndex```, ```GenreIndexItem```   |

##  Main Content :: Collection

| Route    | Components |
|-----------------|-----------|
| ```/collection/playlists``` | ```PlaylistIndex```, ```PlaylistIndexItem```   |
| ```/collection/made-for-you``` | ```DiscoverIndex```, ```DailyMixes```   |
| ```/collection/tracks``` | ```TracksIndex```, ```TracksIndexItem```   |
| ```/collection/podcasts``` | ```PodcastsIndex```, ```PodcastsIndexItem```   |

##  Main Content :: Show

| Route    | Components |
|-----------------|-----------|
| ```/artists/artistId``` | ```ArtistShow```  |
| ```/albums/albumId``` | ```AlbumShow``` |
| ```/podcasts/podcastId``` | ```PodcastShow```|
| ```/collection/playlists/playlistId``` | ```PlaylistShow``` |
| ```/collection/playlists/new``` | ```PlaylistForm```|
| ```/search``` | ```SearchForm```   |
| ```/search/results/queryString``` | ```SearchForm```, ```SearchResultsIndex```, ```SearchResultsIndexItem```   |







