# Postgress DB Schema

## `users`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`username`        |string      |not null, indexed, unique      |
|`email`           |string      |not null, indexed, unique      |
|`password_digest` |string      |not null                       |
|`saved_posts`     |array       |                               |
|`profile_pic`     |string      |                               |



## `posts`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null, indexed, unique      |
|`hashtag`         |string      |                               |
|`content`         |string      |not null                       |
|`timestamp`       |date        |not null                       |


## `comments`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null                       |
|`post_id`         |bigint      |not null                       |
|`content`         |string      |not null                       |
|`timestamp`       |date        |not null                       |

## `likes`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`user_id`         |bigint      |not null                       |
|`post_id`         |bigint      |not null                       |


