`User Table`

| Column_Name       | Data Type | Details                   |   |   |
|-------------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `email`           | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null                  |   |   |
| `session_token`   | string    | not null, indexed, unique |   |   |
| `created_at`      | datetime  | not null                  |   |   |
| `update_at`       | datetime  | not null                  |   |   |

`Post Table`

| Column_Name  | Data Type | Details                       |   |   |
|--------------|-----------|-------------------------------|---|---|
| `id`         | integer   | not null, primary key, unique |   |   |
| `author_id`  | integer   | not null, foreign Key,indexed |   |   |
| `body`       | text      |                               |   |   |
| `hashtags`   | string    |                               |   |   |
| `created_at` | datetime  | not null                      |   |   |
| `update_at`  | datetime  | not null                      |   |   |
| `private`    | boolean   | not null, default false       |   |   |


`Comment Table`

| Column_Name  | Data Type | Details                       |   |   |
|--------------|-----------|-------------------------------|---|---|
| `id`         | integer   | not null, primary key, unique |   |   |
| `author_id`  | integer   | not null, foreign Key,indexed |   |   |
| `body`       | text      |                               |   |   |
| `post_id`    | integer   | not null, foreign Key,indexed |   |   |
| `created_at` | datetime  | not null                      |   |   |
| `update_at`  | datetime  | not null                      |   |   |


`Like Table`

| Column_Name  | Data Type | Details                       |   |   |
|--------------|-----------|-------------------------------|---|---|
| `id`         | integer   | not null, primary key, unique |   |   |
| `liker_id`   | integer   | not null, foreign Key,indexed |   |   |
| `post_id`    | integer   | not null, foreign Key,indexed |   |   |
| `created_at` | datetime  | not null                      |   |   |
| `update_at`  | datetime  | not null                      |   |   |


`Reblog Table`

| Column_Name    | Data Type | Details                       |   |   |
|----------------|-----------|-------------------------------|---|---|
| `id`           | integer   | not null, primary key, unique |   |   |
| `reblogger_id` | integer   | not null, foreign Key,indexed |   |   |
| `post_id`      | integer   | not null, foreign Key,indexed |   |   |
| `created_at`   | datetime  | not null                      |   |   |
| `update_at`    | datetime  | not null                      |   |   |