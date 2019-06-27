# Database Schema

## **```users```**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```followers```  | integer  | not null, foreign key, array: true, default: []              |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |


## **```artists```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```name```        | string    | not null, indexed     |
| ```about```       | text      |                       |
| ```followers```  | integer  | not null, array: true, default: []              |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |


## **```albums```**


| column name  | data type | details                                          |
|--------------|-----------|--------------------------------------------------|
| id           | integer   | not null, primary key                            |
| title        | string    | not null                                         |
| type         | string    | not null |
| artist_id    | integer   | not null, foreign key                            |
| release_date | datetime  | not null                                         |

## **```tracks```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null, indexed     |
| ```length```      | integer   | not null              |
| ```artist_id```   | integer   | not null, foreign key |
| ```album_id```    | integer   | not null, foreign key |
| ```playlist_id``` | integer   | foreign key           |


## **```playlists```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null              |
| ```description``` | text      |                       |
| ```user_id```     | integer   | not null, foreign key |
| ```playlist_followers```     | integer   | not null, foreign key, array: true, default: [] |


## **```playlist items```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```playlist_id``` | integer   | not null, foreign key |
| ```track_id```    | integer   | not null, foreign key |
| ```position```    | integer   | not null              |


## **```shows```**


| column name | data type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```title```       | string    | not null, indexed     |
| ```author_id```   | integer   | not null, foreign key |
| ```about```       | text      | not null              |


## **```show episodes```**

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| ```id```           | integer   | not null, primary key |
| ```title```        | string    | not null, indexed     |
| ```release_date``` | datetime  | not null              |
| ```show_id```      | integer   | not null, foreign key |
| ```author_id```    | integer   | not null, foreign key |
| ```length```       | integer   | not null              |