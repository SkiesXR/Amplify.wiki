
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
| ```signup```        | ``` SessionForm```    |
| ```login```         |  ``` SessionForm```    |

##  Main Content :: Users

| Route    | Components |
|-----------------|-----------|
| ```users/:userId``` | ```Profile```   |

##  Main Content :: Collection

| Route    | Components |
|-----------------|-----------|
| ```collection/playlists``` | ```PlaylistIndex```, ```PlaylistIndexItem```   |
| ```collection/made-for-you``` | ```Discover```, ```DailyMixes```   |
| ```collection/tracks``` | ```TracksIndex```, ```TracksIndexItem```   |
| ```collection/podcasts``` | ```PodcastsIndex```, ```PodcastsIndexItem```   |






