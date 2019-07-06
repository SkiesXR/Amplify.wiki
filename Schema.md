# Database Schema

## **```user```**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```image_url```   | string    |                       |

* ```user``` has many ```playlists```
* ```user``` has many followers (```follows```)
* ```user``` has many people he/she follows (```follows```)
* ```user``` has many songs he/she liked (```likes```)

## **```follows```**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```leader_id```     | integer   | not null, foreign key     |
| ```follower_id```     | integer   | not null, foreign key     |

* ```follower_id``` references ```users``` table
* ```leader_id``` references ```users``` table
* ```[ follower_id, leader_id] unique: true```
* ```user``` has many leaders
* ```user``` has many followers

## **```likes```**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```user_id```     | integer   | not null, foreign key     |
| ```track_id```     | integer   | not null, foreign key     |

* ```track_id``` references the ```tracks``` table
* ```user_id``` references the ```user``` table
* ```[track_id, user_id]``` ```unique: true```
* ```like``` belongs to a user and a track

## **```genres```**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```category```        | string    | not null, indexed, unique |

* ```genre``` has many ```artists```

## **```artist```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```name```        | string    | not null, indexed     |
| ```bio```       | text      |                       |
| ```image_url```   | string    |                       |

* ```artist``` has many ```tracks```
* ```artist``` has many ```albums```


## **```album```**


| column name  | data type | details                                          |
|--------------|-----------|--------------------------------------------------|
| ```id```           | integer   | not null, primary key                            |
| ```title```        | string    | not null, indexed                                      |
| ```type```         | string    | not null |
| ```artist_id```    | integer   | not null, foreign key                            |
| ```release_date``` | datetime  | not null                                         |
| ```image_url```   | string    | not null                      |

* ```artist_id``` references ```artist``` table
* ```album``` belongs to an ```artist```
* ```album``` has many ```tracks```

## **```tracks```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null, indexed     |
| ```length```      | string  | not null              |
| ```artist_id```   | integer   | not null, foreign key |
| ```album_id```    | integer   | not null, foreign key |

* ```artist_id``` references ```artists``` table
* ```album_id``` references ```albums``` table
* ```track``` belongs to an ```album```
* ```track``` belongs to an ```artist```
* ```track``` has many ```likes```

## **```playlist```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null, indexed              |
| ```description``` | text      |                       |
| ```user_id```     | integer   | not null, foreign key |

* ```[ title, user_id] unique: true```
* ```user_id``` references the ```user``` table
* ```playlist``` belongs to a ```user```
* ```playlist``` has many ```tracks```


## **```playlist_items```**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```playlist_id``` | integer   | not null, foreign key |
| ```track_id```    | integer   | not null, foreign key |
| ```position```    | integer   | not null              |

* ```playlist_id``` references ```playlist``` table
* ```track_id``` references ```tracks``` table
* ```[playlist_id, track_id] unique: true```
* ```playlist item``` belongs to a ```playlist```
* ```playlist item``` belongs to a ```track```

## **```show```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null, indexed     |
| ```author```      | integer   | not null |
| ```description``` | text      | not null        |
| ```image_url```   | string    | not null              |

* ```show``` has many ```show_episodes```


## **```show_episodes```**

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| ```id```           | integer   | not null, primary key |
| ```title```        | string    | not null, indexed     |
| ```description```  | text    | not null, indexed     |
| ```release_date``` | datetime  | not null              |
| ```show_id```      | integer   | not null, foreign key |
| ```length```       | string   | not null              |

* ```show_id``` references ```show``` table
* ```[title, show_id] unique: true```
* ```show_episode``` belongs to a ```show```