# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user info for...
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `server`
* `GET /api/servers` - return info about server, e.g., name, owner_id, server_type (public / direct)
* `POST /api/servers` - create new server
* `DELETE /api/server/:id` - unsubscribe from a server

### `channel`
* `GET /api/channels` - return info about channel, e.g., name, server_id, channel_type (text / voice)
* `POST /api/channels` - create new server
* `DELETE /api/server/:id` - unsubscribe from a server

### `message`

### `reaction`

# Frontend Routes
