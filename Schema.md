# Postgres Database Schema #

## **`users`** ##
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `username` | string |not null, indexed, unique| 
| `email` | string |not null, indexed, unique| 
| `password_digest` | string | not null | 
| `session_token` | string |not null, indexed, unique | 
| `created_at` | string |not null | 
| `updated_at` | string |not null | 
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
***

## **`servers`** ##
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `private` | boolean | not null |
| `name` | string |not null, indexed, unique| 
| `owner_id` | integer | not null, indexed, foreign key | 
| `created_at` | string |not null | 
| `updated_at` | string |not null | 
* `owner_id` references `users`
* index on `name, unique: true`
* index on `owner_id, unique: true`
* `private` is used to determine a direct message server or multi-user server
***

## **`server_users`** ##
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `server_id` | integer | not null, indexed, foreign key | 
| `user_id` | integer | not null, indexed, foreign key | 
| `created_at` | string |not null | 
| `updated_at` | string |not null | 
* `users` `has_many` `servers` through `server_id`
* `servers` `has_many` `users` through `user_id`
* index on `[:user_id, :server_id], unique: true`
***

## **`channels`** ##
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `name` | string |not null | 
| `server_id` | integer | not null, indexed, foreign key | 
| `created_at` | string |not null | 
| `updated_at` | string |not null | 
* `server_id` references `servers`
* index on `server_id`
***

## **`messages`** ##
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key|
| `body` | string |not null | 
| `channel_id` | integer | not null, indexed, foreign key | 
| `author_id` | integer | not null, indexed, foreign key | 
| `created_at` | string |not null | 
| `updated_at` | string |not null | 
* `channel_id` references `channels`
* `author_id` references `users`
* index on `channel_id`
* index on `author_id`
***

