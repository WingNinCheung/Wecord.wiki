# Backend Route

## Servers
* GET /api/servers/:serverId - read a single server
* GET /api/servers - read all servers
* POST /api/servers - create a new server
* PUT /api/servers/:serverId  - update server info
* DELETE /api/servers/:serverId - delete a server

## Channels
* GET /api/servers/:serverId/channels - read all channels of a server
* GET /api/servers/:serverId/channels/:channelId - read a single channel
* POST /api/servers/:serverId/channels - create a new channel
* PUT /api/servers/:serverId/channels/:channelId - edit a channel title
* DELETE /api/servers/:serverId/channels/:channelId - remove a channel

## Private/Public Messages
* GET /api/:serverId/:channelId
* POST /api/:serverId/:channelId
* PUT /api/:servierId/:channelId/:messageId
* DELETE  /api/:serverId/:channelId/:messageId

