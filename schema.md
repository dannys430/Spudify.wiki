| USERS             |          |                              |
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
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| PLAYLISTS         |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| description       | text     |                              |
| user_id           | integer  | not null, indexed            |
| private           | boolean  | not null, default false      |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| ARTISTS           |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| verified          | boolean  | not null, default false      |
| bio               | text     | not null                     |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| ALBUMS            |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| year              | date     | not null                     |
| artist_id         | integer  | not null, indexed            |
| explicit          | boolean  | not null, default false      |
| created_at        | datetime | not null                     |
| updated_at        | datetime | not null                     |
|                   |          |                              |
| SONGS             |          |                              |
| column name       | datatype | details                      |
| name              | string   | not null, indexed            |
| year              | date     | not null                     |
| playlist_id       | integer  | not null???, indexed         |
| album_id          | integer  | not null???, indexed         |
| liked             | boolean  | not null, default false      |
| duration          | integer  | not null                     |
| listens_count     | integer  | not null, default 0          |
| rating            | integer  |                              |
| explicit          | boolean  | not null, default: false     |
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