
| **USERS**             |          |                              |
|-------------------|----------|------------------------------|
| **column name**       | **datatype** | **details**                      |
| email             | string   | not null, unique, indexed    |
| password_digest   | string   | not null                     |
| session_token     | string   | not null, unique, indexed    |
| name              | string   | not null                     |
| username          | string   | not null, unique, indexed    |
| birth_date        | date     | not null                     |
| gender            | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **PLAYLISTS**         |          |                              |
| **column name**       | **datatype** | **details**                      |
| playlist_name     | string   | not null, indexed            |
| description       | text     |                              |
| user_id           | integer  | not null, indexed            |
| private           | boolean  | not null, default false      |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **ARTISTS**           |          |                              |
| **column name**       | **datatype** | **details**                      |
| artist_name       | string   | not null, indexed            |
| bio               | text     |                              |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **ALBUMS**            |          |                              |
| **column name**       | **datatype** | **details**                      |
| album_name        | string   | not null, indexed            |
| year              | date     | not null                     |
| artist_id         | integer  | not null, indexed            |
| explicit          | boolean  | not null, default false      |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **SONGS**             |          |                              |
| **column name**       | **datatype** | **details**                      |
| song_name         | string   | not null, indexed            |
| year              | date     | not null                     |
| album_id          | integer  | not null???, indexed         |
| duration          | integer  | not null                     |
| explicit          | boolean  | not null, default: false     |
| song_url          | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **PLAYLIST SONGS**    |            |                                |
| **column name**       | **datatype**   | **details**                        |
| playlist_id       | integer    | not null, indexed              |
| song_id           | integer    | not null, indexed              |
| created_at        | datetime   | not null                       |
| updated_at        | datetime   | not null                       |
|                   |            |                                |
| **PLAYS**             |            |                                |
| **column name**       | **datatype** | **details**                      |
| playable_id          | bigint | polymorphic: true, index: true |
| playable_type           | string    |                                |
| plays           | integer    |                                |
| created_at        | datetime   | not null                       |
| updated_at        | datetime   | not null                       |
|                   |            |                                |
| **LIKES**             |            |                                |
| **column name**       | **datatype** | **details**                      |
| likeable_id          | bigint | polymorphic: true, index: true |
| likeable_type           | string    |                                |
| likes           | integer    |                                |
| created_at        | datetime   | not null                       |
| updated_at        | datetime   | not null                       |
|                   |            |                                |
| **FOLLOWS**           |            |                                |
| **column name**       | **datatype** | **details**                      |
| followable_id        | bigint | polymorphic: true, index: true |
| followable_type           | string    |                                |
| likes           | integer    |                                |
| created_at        | datetime   | not null                       |
| updated_at        | datetime   | not null                       |