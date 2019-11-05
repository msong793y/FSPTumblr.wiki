`users`

| Column_Name       | Data Type | Details                   | 
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     | 
| `username`        | string    | not null, indexed, unique |   
| `email`           | string    | not null, indexed, unique |  
| `password_digest` | string    | not null                  |   
| `session_token`   | string    | not null, indexed, unique |   
| `created_at`      | datetime  | not null                  |   
| `update_at`       | datetime  | not null                  | 

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true 

`posts`

| Column_Name  | Data Type | Details                       |  
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, primary key, unique |   
| `author_id`  | integer   | not null, foreign Key,indexed |   
| `body`       | text      |                               |   
| `hashtags`   | string    |                               |   
| `created_at` | datetime  | not null                      |  
| `update_at`  | datetime  | not null                      |   
| `private`    | boolean   | not null, default false       |   
* author_id references users
* index on [:id, :author_id]

`likes`

| Column_Name  | Data Type | Details                       |   
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, primary key, unique |  
| `liker_id`   | integer   | not null, foreign Key,indexed | 
| `post_id`    | integer   | not null, foreign Key,indexed |  
| `created_at` | datetime  | not null                      |   
| `update_at`  | datetime  | not null                      |  

* `post_id` references posts
* `liker_id` references users
* index on [:`post_id`, :`user_id`] 


`reblogs`

| Column_Name    | Data Type | Details                       |   
|----------------|-----------|-------------------------------|
| `id`           | integer   | not null, primary key, unique |  
| `reblogger_id` | integer   | not null, foreign Key,indexed | 
| `author_id`    | integer   | not null, foreign Key,indexed | 
| `post_id`      | integer   | not null, foreign Key,indexed |
| `body`         | text      |                               |
| `created_at`   | datetime  | not null                      |   
| `update_at`    | datetime  | not null                      |   

* `reblogger_id`` references users
* `author_id` references users
* `post_id` references posts
* index on [:`user_id`, :`reblogger_id`, :`post_id`]