# **USERS**
| **column name**     | **datatype** | **details**                      |
|-----------------|-----------|------------------------------|
| email           | string    | not null, unique, indexed    |
| username        | string    | not null, unique, indexed    |
| password_digest | string    | not null                     |
| session_token   | string    | not null, unique, indexed    |
| date of birth   | ?         | not null                     |
| gender          | string    | not null                     |
| country         | string    | not null, IP geolocation API |
| premium plan    | boolean   | not null, default false      |
| profile photo   | string    | Active Storage gem           |
| phone number    | string    |                              |
| created_at      | datetime  | not null                     |
| updated_at      | datetime  | not null                     |

# **PLAYLISTS**
| **column name**     | **datatype** | **details**  |
|--------------|----------|-------------------------|
| name         | string   | not null, indexed       |
| creator      | string   | not null                |
| duration     | ?        | not null                |
| song count   | integer  | not null                |
| private      | boolean  | not null, default false |
| playlist url | string   | not null                |
| created_at   | datetime | not null                |
| updated_at   | datetime | not null                |

# **PLAYLISTS**
| **column name**     | **datatype** | **details**  |
|--------------|----------|-------------------------|
| name         | string   | not null, indexed       |
| creator      | string   | not null                |
| duration     | ?        | not null                |
| song count   | integer  | not null                |
| private      | boolean  | not null, default false |
| playlist url | string   | not null                |
| created_at   | datetime | not null                |
| updated_at   | datetime | not null                |

# **SONGS**
**| column name  | datatype | details                 |**
|--------------|----------|-------------------------|
| name         | string   | not null, indexed       |
| artist_id    | integer  | not null, indexed       |
| duration     | ?        | not null                |
| liked        | boolean  | not null, default false |
| song url     | string   | not null                |
| created_at   | datetime | not null                |
| updated_at   | datetime | not null                |

# **ARTISTS**
**| column name  | datatype | details                 |**
|--------------|----------|-------------------------|
| name         | string   | not null, indexed       |
| verified     | boolean  | not null, default false |
| listeners/mo | integer  |                         |
| about        | text     |                         |
| top 5 songs  | ?        | ?                       |
| artist url   | string   | not null                |
| created_at   | datetime | not null                |
| updated_at   | datetime | not null                |