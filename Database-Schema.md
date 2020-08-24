# Postgres Database Schema

## **`users`**
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token` | string    | not null, indexed, unique
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`stories`**
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `      | string    | not null
`subtitle  `      | string    | not null
`body  `      | text    | not null
`author_id` | string    | not null, indexed, foreign key
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
* `author_id` references `users` 
* index on `author_id`

## **`comments`**
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`comment  `      | text    | not null
`commenter_id` | integer    | not null, indexed, foreign key
`parent_comment_id` | integer | indexed, foreign key
`story_id` | integer    | not null, indexed, foreign key
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
* `parent_comment_id` references `comments` 
* `commenter_id` references `users` 
* `story_id` references `stories` 
* index on `parent_comment_id`
* index on `commenter_id`
* index on `story_id`

## **`follows`**
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`followed_id `      | integer    | not null, indexed, foreign key
`follower_id `      | integer    | not null, indexed, foreign key
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
* `followed_id` references `users` 
* `follower_id` references `users` 
* index on `followed_id`
* index on `follower_id`

## **`likes`**
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`liker_id `      | integer    | not null, indexed, foreign key
`likeable_id `      | integer    | not null, indexed, foreign key
`likeable_type `      | string    | not null
`created_at` | datetime    | not null
`updated_at` | datetime    | not null
* `liker_id` references `users` 
* `likeable_id` is a polymorphic id for `stories` and `comments`
* `likeable_type` references `stories` or `comments`
* index on `[:story_id, :liker_id], unique: true`