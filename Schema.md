# Postgress DB Schema

## `users`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`username`        |string      |not null, indexed, unique      |
|`email`           |string      |not null, indexed, unique      |
|`password_digest` |string      |not null                       |
|`profile_pic`     |string      |                               |

- has_many likes

- has_many posts

## `posts`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null, indexed, unique      |
|`content`         |string      |not null                       |
|`timestamp`       |date        |not null                       |

- has_many comments

- has_many likes

- has_many hashtags

## `comments`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null                       |
|`post_id`         |bigint      |not null                       |
|`content`         |string      |not null                       |
|`timestamp`       |date        |not null                       |
- belongs_to author
- belongs_to post

## `likes`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`user_id`         |bigint      |not null                       |
|`post_id`         |bigint      |not null                       |

- belongs_to author

- belongs_to post

## `hashtags`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`post_id`         |bigint      |not null                       |
??
