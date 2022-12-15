# Postgress DB Schema

## `users`
|column name       |data type   |details                        |
|------------------|------------|-------------------------------|
|`id`              |bigint      |not null, primary key          |
|`username`        |string      |not null, indexed, unique      |
|`email`           |string      |not null, indexed, unique      |
|`password_digest` |string      |not null                       |
