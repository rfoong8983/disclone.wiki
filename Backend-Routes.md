# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns info about multiple users
* `GET /api/users/:id` returns info about single user; may be able to get rid of this if I have current_user available in Frontend
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `server`
* `GET /api/servers` - return info about multiple servers, e.g., name, owner_id, server_type (public / direct)
* `POST /api/servers` - create new server
* `DELETE /api/server/:id` - unsubscribe from a server

### `channel`
* `GET /api/channels` - return info about channel, e.g., name, server_id, channel_type (text / voice)
* `POST /api/channels` - create new server
* `DELETE /api/server/:id` - unsubscribe from a channel

### `message`
* `GET /api/channels/:channel_id/messages` - nested under channels since messages belong to channels
* `POST /api/channels/:channel_id/messages` - create new message in channel
* `DELETE /api/channels/:channel_id/messages/:id` - delete specific message in channel

***
***

Note: only `GET` routes for multiple servers, channels, and messages included since a user will never need access to an individual unit. 
 - Accessing an individual user, server, or channel can be done so by filtering down data from API via current_user/server/channel ID's from the Frontend store. See [Sample State](https://github.com/rfoong8983/disclone/wiki/Sample-State)
***

***
