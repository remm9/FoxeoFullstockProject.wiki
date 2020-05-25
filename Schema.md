# Postgres Database Schema

## users

| Column name    | Data type   | Description             |
| ---------------| ----------- |-------------------------|
| id             | integer     |not null, primary key    |
| username       | string      |not null, indexed, unique|
| email	         | string      |not null, indexed, unique|
| password_digest| string      |not null                 |
| session_token  |string       |not null, indexed, unique|
| created_at	 |datetime     |not null                 |
| updated_at	 |datetime     |not null                 |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## videos

| Column name   | Data type   | Description                  |
| ------------- | ----------- |------------------------------|
| id            | integer     |not null, primary key         |
| video         | string      |not null, indexed, unique     |
| owner_id      | integer     |not null, indexed, foreign key|
| created_at	| datetime    |not null                      |
| updated_at	| datetime    |not null                      |

* owner_id references users
* index on owner_id

## comments 

| Column name   | Data type   | Description                  |
| ------------- | ----------- |------------------------------|
| id            | integer     |not null, primary key         |
| body          | string      |not null                      |
| author_id     | integer     |not null, indexed, foreign key|
| created_at	| datetime    |not null                      |
| updated_at	| datetime    |not null                      |

* author_id references users
* index on author_id

## likes 

| Column name   | Data type   | Description                  |
| ------------- | ----------- |------------------------------|
| id            | integer     |not null, primary key         |
| user_id       | integer     |not null, indexed, foreign key|
| video_id      | integer     |not null, indexed, foreign key|
| created_at	| datetime    |not null                      |
| updated_at	| datetime    |not null                      |

* user_id references users
* video_id references video
* index on [:video_id, :user_id], unique: true