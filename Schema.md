# Postgres Database Schema

## `users`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `password_digest` | integer | not null |
| `session_token` | string | not null, unique, indexed |
| `birthday` | integer | not null |
| `first_name` | string | not null |
| `last_name` | integer | not null |
| `gender` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `friends`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `friend_one_id` | integer | not null, indexed, foreign key |
| `friend_two_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `friendship_request`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `requester_id` | integer | not null, indexed, foreign key |
| `requestee_id` | integer | not null, indexed, foreign key |
| `accepted` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `posts`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `receiver_id` | integer | not null, indexed, foreign key | 
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `comments`

| column name | data type | details |
| :--- | :--- | :--- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `post_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `parent_comment` | integer | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
