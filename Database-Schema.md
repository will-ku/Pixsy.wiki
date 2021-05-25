|      Column     | Data Type |          Details          |   |   |
|:---------------:|:---------:|:-------------------------:|---|---|
| id              | integer   | not null                  |   |   |
| name            | string    | not null                  |   |   |
| email           | string    | not null, indexed, unique |   |   |
| password_digest | string    | not null                  |   |   |
| session_token   | string    | not null, unique, indexed |   |   |
| created_at      | datetime  | not null                  |   |   |
| updated_at      | datetime  | not null                  |   |   |