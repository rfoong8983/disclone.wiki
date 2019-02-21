## `Server`
|      **column**      |      **data_type**      |      **details**      |
| -------------------- | ----------------------- | --------------------- |
| id                   |         integer         |     not null, PK      |
| owner_id             |         integer         |     not null, FK      |
| server_name          |         varchar(40)     | not null, index: true, unique
| is_direct?           |         bool            |       not null        |

index on server_name, unique: true


## `Channel`
|      **column**      |      **data_type**      |      **details**      |
| -------------------- | ----------------------- | --------------------- |
| id                   |         integer         |     not null, PK
| server_id            |         integer         | not null, FK, index: true
| channel_name         |        varchar(40)      | not null, index: true, unique
| is_text?             |           bool          |       not null

index on channel_name, unique: true

index on server_id


## `User`
|      **column**      |      **data_type**      |      **details**      |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, PK
| alias                | varchar(40)             | not null, index: true, unique
| username             | varchar(40)             | not null, index: true, unique
| pw_digest            | varchar(40)             | not null
| server_id            |    integer              | FK, index: true
| curr_channel_id      |    integer              | FK
| curr_voice_id        |    integer              | FK
| session_token        | varchar(255)            | not null, index: true

index on username, alias, unique: true

index on alias, unique: true

index on server_id

index on session_token


## `Message`
|      **column**      |      **data_type**      |      **details**      |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, PK
| channel_id           |    integer              | not null, FK, index: true
| author_id            |    integer              | not null, FK
| body                 |    text                 | not null
| type                 | varchar(40)             | not null

index on channel_id


## `Reactions`
|      **column**      |      **data_type**      |      **details**      |
| -------------------- | ----------------------- | --------------------- |
| id                   |    integer              | not null, PK
| message_id           |    integer              | not null, FK, index: true
| reactor_id           |    integer              | not null, FK, index: true
| body                 | varchar(30)             | not null

index on message_id

index on reactor_id