| **USERS**             |          |                              |
|-------------------|----------|------------------------------|
| column name       | datatype | details                      |
| email             | string   | not null, unique, indexed    |
| password_digest   | string   | not null                     |
| session_token     | string   | not null, unique, indexed    |
| name              | string   | not null                     |
| username          | string   | not null, unique, indexed    |
| birth_date        | date     | not null                     |
| gender            | string   | not null                     |
| phone number      | string   |                              |
| country           | string   | not null, IP geolocation API |
| premium           | boolean  | not null, default false      |
| playlist_count    | integer  | not null, default 0          |
| follower_count    | integer  | not null, default 0          |
| profile photo     | ???      | Active Storage gem           |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **PLAYLISTS**         |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| description       | text     |                              |
| user_id           | integer  | not null, indexed            |
| likes_count       | integer  | not null, default 0          |
| duration          | integer  | not null, default 0          |
| song_count        | integer  | not null, default 0          |
| private           | boolean  | not null, default false      |
| playlist photo    | ???      | Active Storage gem           |
| playlist url      | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **ARTISTS**           |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| verified          | boolean  | not null, default false      |
| monthly_listeners | integer  | not null, default 0          |
| follower count    | integer  | not null, default 0          |
| bio               | text     | not null                     |
| top 5 songs       | ???      | ???                          |
| artist photo      | ???      | Active Storage gem           |
| artist url        | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **ALBUMS**            |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| year              | date     | not null                     |
| explicit          | boolean  | not null, default false      |
| artist_id         | integer  |                              |
| likes_count       | integer  | not null, default 0          |
| duration          | integer  | not null, default 0          |
| song_count        | integer  | not null                     |
| album photo       | ???      | Active Storage gem           |
| album url         | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| **SONGS**             |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| year released     | ?        | not null                     |
| artist_id         | integer  | not null, indexed            |
| duration          | ?        | not null                     |
| liked             | boolean  | not null, default false      |
| private           | boolean  | not null, default false      |
| explicit          | boolean  | not null                     |
| rating            | integer  |                              |
| listens counter   | integer  |                              |
| song photo        | ?        | Active Storage gem           |
| song url          | string   | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |
|                   |          |                              |