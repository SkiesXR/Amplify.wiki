# Backend Routes

## HTML
* ```GET / StaticPagesController#root```

## API Endpoints

###  ```sessions```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

###  ```users```
* ```GET /api/users``` - Retrieve a user
* ```POST /api/users``` - Sign up a user

###  ```artists```
* ```GET /api/artists/``` - Retrieve all artists
* ```GET /api/artists/:id``` - Retrieve an artist

###  ```albums```
* ```GET /api/albums``` - Retrieve all albums
* ```GET /api/artists/:id``` - Retrieve an album

###  ```tracks```
* ```GET /api/tracks``` - Retrieve all tracks
* ```GET /api/tracks/:id``` - Retrieve a track

###  ```playlists```
* ```GET /api/playlists``` - Retrieve a user's playlists
* ```GET /api/playlists/:id``` - Retrieve a user's playlist
* ```POST /api/playlists``` - Create a new playlist
* ```PATCH /api/playlists/:id``` - Update a user's playlist
* ```DELETE /api/playlists/:id``` - Delete a user's playlist

###  ```podcasts```
* ```GET /api/podcasts``` - Retrieve all podcasts
* ```GET /api/podcasts/:id``` - Retrieve a podcast