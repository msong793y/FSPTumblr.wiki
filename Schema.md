'User Table'

| Column_Name       | Data Type | Details                   |   |   |
|-------------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `email`           | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null                  |   |   |
| `session_token`   | string    | not null, indexed, unique |   |   |
| `created_at`      | datetime  | not null                  |   |   |
| `update_at`       | datetime  | notnull                   |   |   |