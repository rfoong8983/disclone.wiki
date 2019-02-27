## `Servers`
|      `column`      |      `data_type`      |      `details`      |
| -------------------- | ----------------------- | --------------------- |
| id                   |         integer         |     not null, Primary Key      |
| owner_id             |         integer         |     not null, Foreign Key     |
| server_name          |         varchar(40)     | not null, index: true, unique

Foreign Key: `owner_id` maps to `Users` table

index on `owner_id`, `server_name`, unique: true

## `Channels`
|      `column`      |      `data_type`      |      `details`      |
| -------------------- | ----------------------- | --------------------- |
| id                   |         integer         |     not null, Primary Key
| server_id            |         integer         | not null, Foreign Key, index: true
| channel_name         |        varchar(40)      | not null, index: true, unique

Foreign Key: `server_id` maps to `Servers` table

index on `server_id`, `channel_name`, unique: true

index on `channel_name`

## `Users`
|      `column`      |      `data_type`      |     `details`      |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, Primary Key
| username                | varchar(40)             | not null, index: true, unique
| email             | varchar(40)             | not null, index: true, unique
| pw_digest            | varchar(40)             | not null
| session_token        | varchar(255)            | not null, index: true

index on `email`, `username`, unique: true

index on `alias`, unique: true

index on `session_token`

## `Server Subscriptions`
|       `column`       |       `data_type`       |       `details`       |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, Primary Key |
| server_id            |    integer              | not null, Foreign Key |
| user_id              |    integer              | not null, Foreign Key |

Foreign Key: `server_id` maps to `Servers` table

Foreign Key: `user_id` maps to `Users` table

index on `server_id`

index on `user_id`

## `Channel Subscriptions`
|       `column`       |       `data_type`       |       `details`       |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, Primary Key |
| channel_id           |    integer              | not null, Foreign Key |
| user_id              |    integer              | not null, Foreign Key |

Foreign Key: `channel_id` maps to `Channels` table

Foreign Key: `user_id` maps to `Users` table

index on `channel_id`

index on `user_id`

## `Messages`
|      `column`      |      `data_type`      |      `details`      |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, Primary Key
| channel_id           |    integer              | not null, Foreign Key, index: true
| author_id            |    integer              | not null, Foreign Key
| body                 |    text                 | not null
| type                 | varchar(40)             | not null

Foreign Key: `channel_id` maps to `Channels` table

Foreign Key: `author_id` maps to `Users` table

index on `channel_id`