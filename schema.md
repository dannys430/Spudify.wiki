| column name     | data type | constraints               |
|-----------------|-----------|---------------------------|
| email           | string    | not null, unique, indexed |
| username        | string    | not null, unique          |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique          |
| date of birth   | ?         | not null                  |
| gender          | string    | not null                  |
| country         | string    |                           |
| premium?        | boolean   | not null                  |
|                 |           |                           |
| created_at      | datetime  |                           |
| updated_at      | datetime  |                           |