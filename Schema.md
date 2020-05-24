# Postgres Database Schema

## `users`

| column name | data type | details |
| :---: | :---: | :---: |
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `password_digest` | integer | not null |
| `session_token` | string | not null, unique, indexed |
| `birthday` | integer | not null |
| `first_name` | string | not null |
| `last_name` | integer | not null |
| `gender` | string | not null |

## `friends`


## `wall`


## `newsfeed`


## `posts`


## `comments`

