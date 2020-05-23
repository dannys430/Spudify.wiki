| TYPE     | COLUMN          | CONSTRAINT               |   |   |   |   |   |   |   |   |   |   |   |   |
|----------|-----------------|--------------------------|---|---|---|---|---|---|---|---|---|---|---|---|
|          |                 |                          |   |   |   |   |   |   |   |   |   |   |   |   |
| varchar  | email           | null: false unique: true |   |   |   |   |   |   |   |   |   |   |   |   |
| string   | password_digest | null: false              |   |   |   |   |   |   |   |   |   |   |   |   |
| string   | session_token   | null: false unique: true |   |   |   |   |   |   |   |   |   |   |   |   |
| datetime | created_at      |                          |   |   |   |   |   |   |   |   |   |   |   |   |
| datetime | updated_at      |                          |   |   |   |   |   |   |   |   |   |   |   |   |