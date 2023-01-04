# Postgress DB Schema

## `users`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`username`        |string      |not null, indexed, unique      |
|`email`           |string      |not null, indexed, unique      |
|`password_digest` |string      |not null                       |
|`session_token`   |string      |not null, indexed, unique      |
|`profile_pic`     |text        |not null, default: 'pic_url'   |
|`bio`             |text        |                               |
|`created_at`      |datetime    |not null                       |
|`updated_at`      |datetime    |not null                       |


- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many likes
- has_many posts
- has_many follows
- has_many followers

## `posts`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`author_id`       |bigint      |not null, indexed, foreign_key |
|`title`           |string      |                               |
|`body`            |text        |not null                       |
|`content_url`     |text        |                               |
|`hashtags`        |string      |                               |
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
|`author_id`       |bigint      |not null, indexed, foreign_key |
|`post_id`         |bigint      |not null, indexed, foreign_key |
|`body`            |string      |not null                       |
|`timestamp`       |date        |not null                       |
|`created_at`      |datetime    |not null                       |

- author_id references users
- post_id references posts
- belongs_to author
- belongs_to post
- has_many likes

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
- belongs_to comment

## `follows`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`user_id`         |bigint      |not null, indexed, foreign_key |
|`follower_id`     |bigint      |not null, indexed, foreign_key |
|`created_at`      |datetime    |not null                       |

- user_id references users
- follower_id references users
- [user_id, follower_id] is unique
- user_id belongs_to user

## `hashtags`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`post_id`         |bigint      |not null, indexed, foreign_key |
|`created_at`      |datetime    |not null                       |

??
