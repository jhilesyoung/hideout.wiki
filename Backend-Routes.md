# HTML
* `GET / StaticPagesController#root`
# API Endpoints
**`Users`**
* `GET /api/users/:id` `UsersController#Show`
* `POST /api/users` `UsersController#Create`
> 
**`Session`**
* `GET /api/session/` `SessionsController#Show`
* `DELETE /api/session/` `SessionsController#Destroy`
> 
**`Servers`**
* `GET /api/channels/:server_id` `ServersController#Show`
* `CREATE /api/channels/:server_id` `ServersController#Create`
* `PATCH /api/channels/:server_id` `ServersController#Update`
* `DELETE /api/channels/:server_id` `ServersController#Destroy`
>
**`Channels`**
* `GET /api/channels/:server_id/:channel_id` `ChannelsController#Show`
* `CREATE /api/channels/:server_id/:channel_id` `ChannelsController#Create`
* `PATCH /api/channels/:server_id/:channel_id` `ChannelsController#Update`
* `DELETE /api/channels/:server_id/:channel_id` `ChannelsController#Destroy`
>
**`Messages`**
* `GET /api/channels/@me/:message_id` `MessagesController#Show`
* `CREATE /api/channels/@me/:message_id` `MessagesController#Create`
* `PATCH /api/channels/@me/:message_id` `MessagesController#Update`
* `DELETE /api/channels/@me/:message_id` `MessagesController#Destroy`



