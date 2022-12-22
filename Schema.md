# Postgress DB Schema

## `users`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`username`        |string      |not null, indexed, unique      |
|`email`           |string      |not null, indexed, unique      |
|`password_digest` |string      |not null                       |
|`session_token`   |string      |not null, indexed, unique      |
|`profile_pic`     |string      |                               |
|`created_at`      |datetime    |not null                       |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many likes
- has_many posts

## `posts`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null, indexed, foreign_key |
|`content`         |string      |not null                       |
|`timestamp`       |date        |not null                       |
|`created_at`      |datetime    |not null                       |

- author_id references users
- belongs_to user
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
|`created_at`      |datetime    |not null                       |

- belongs_to author
- belongs_to post

## `likes`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`user_id`         |bigint      |not null, indexed, foreign_key |
|`post_id`         |bigint      |not null, indexed, foreign_key |
|`created_at`      |datetime    |not null                       |

- user_id references users
- post_id references post
- belongs_to author
- belongs_to post

## follows
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`user_id`         |bigint      |not null                       |
|`follower_id`     |bigint      |not null                       |
|`created_at`      |datetime    |not null                       |


## `hashtags`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`post_id`         |bigint      |not null                       |
|`created_at`      |datetime    |not null                       |

??
