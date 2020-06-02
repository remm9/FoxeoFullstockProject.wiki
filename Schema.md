# Schema - Database

## users

| column         | data-type   | details                 |
| ---------------| ----------- |-------------------------|
| id             | integer     |not null, primary key    |
| username       | string      |not null, indexed, unique|
| email	         | string      |not null, indexed, unique|
| password_digest| string      |not null                 |
| session_token  |string       |not null, indexed, unique|
| created_at	 |datetime     |not null                 |
| updated_at	 |datetime     |not null                 |

* index on username, has to be unique
* index on email, has to be unique
* index on session_token, has to be unique

## videos

| column                | data-type   | details                      |
| --------------------- | ----------- |------------------------------|
| id                    | integer     |not null, primary key         |
| video's title         | string      |not null                      |
| video's description   | text        |not null                      |
| owner_id              | integer     |not null, indexed, foreign key|
| created_at	        | datetime    |not null                      |
| updated_at	        | datetime    |not null                      |

* owner_id references users
* index on owner_id, has to be unique

## plays (bonus)
| column                | data-type   | details                      |
| --------------------- | ----------- |------------------------------|
| id                    | integer     |not null                      |
| user_id               | integer     |not null                      |
| video_id              | integer     |not null                      |

## comments 

| column        | data-type   | details                      |
| ------------- | ----------- |------------------------------|
| id            | integer     |not null, primary key         |
| body          | string      |not null                      |
| author_id     | integer     |not null, indexed, foreign key|
| video_id      | integer     |not null, indexed, foreign key|
| created_at	| datetime    |not null                      |
| updated_at	| datetime    |not null                      |

* author_id references users
* video_id references video
* index on author_id, has to be unique
* index on video_id, has to be unique

## likes 

| column        | data-type   | details                      |
| ------------- | ----------- |------------------------------|
| id            | integer     |not null, primary key         |
| liker_id       | integer     |not null, indexed, foreign key|
| video_id      | integer     |not null, indexed, foreign key|
| created_at	| datetime    |not null                      |
| updated_at	| datetime    |not null                      |

* user_id references users
* video_id references video
* index on video_id, has to be unique
* user_id, has to be unique
* the combination of video_id and user_id has to be unique (user can't like the same video twice)