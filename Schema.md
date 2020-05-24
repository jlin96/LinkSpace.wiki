# Postgres Database Schema

## `users`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | integer | not null |
| `session_token` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | integer | not null |
| `birthday` | integer | not null |
| `gender` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
   * index on `email, unique: true`
   * index on `session_token, unique: true`

## `friends`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `friend_one_id` | integer | not null, indexed, foreign key |
| `friend_two_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
   * index on `friend_one_id`
   * index on `friend_two_id`
   * both `friend_one_id` and `friend_two_id` references `users`


## `friendship_request`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `requester_id` | integer | not null, indexed, foreign key |
| `requestee_id` | integer | not null, indexed, foreign key |
| `accepted` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
   * index on `requester_id`
   * index on `requestee_id`
   * both `requester_id` and `requestee_id` references `users`


## `posts`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `receiver_id` | integer | not null, indexed, foreign key | 
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
   * index on `author_id`
   * index on `receiver_id`
   * both `author_id` and `receiver_id` references `users`


## `comments`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `post_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
   * index on `author_id`
   * index on `post_id`
   * `author_id` references `users`
   * `post_id` references `posts`
