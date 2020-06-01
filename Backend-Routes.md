# Backend Routes #

## HTML ##

`GET / StaticPagesController#root`
## API Endpoints ##

## **`users`** ##
* `GET /api/users/:id` - returns the user's username, profile picture, servers
* `POST /api/users` - sign up for a user

## **`session`** ##
* `POST /api/session` - log in user
* `DELETE /api/session` - log out user

## **`servers`** ##
* `GET /api/servers` - returns servers
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:id` - edits a server(name, picture)
* `DELETE /api/servers/:id` - removes a server

## **`channels`** ##
* `GET /api/servers/:server_id/channels` - returns channels of a server
* `GET /api/servers/:server_id/channels/:id` - returns channel of a server and its messages
* `POST /api/servers/:server_id/channels` - creates a channel on a server
* `POST /api/servers/:server_id/channels/:id` - edits a channel(name)
* `DELETE /api/servers/:server_id/channels/:id` - removes a channel

## **`messages`** ##
* `POST /api/servers/:server_id/channels/:id/messages` - creates a message on a channel
* `PATCH /api/servers/:server_id/channels/:channel_id/messages/:id` - edits a message
* `DELETE /api/servers/:server_id/channels/:channel_id/messages/:id` - deletes a message