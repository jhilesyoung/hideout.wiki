# HTML
* `GET / StaticPagesController#root`
# API Endpoints
**`Users`**
* `GET /api/users/:id` `UsersController#Show`- modal of users profile(avatar/status)
* `POST /api/users` `UsersController#Create1- renders a create page with necessary fields
> 
**`Session`**
* `GET /api/session/` `SessionsController#Show`- log in
* `DELETE /api/session/` `SessionsController#Destroy`- log out
> 
**`Servers`**
* `GET /api/channels/:server_id` `ServersController#Show`- renders members joined server list
* `CREATE /api/channels/:server_id` `ServersController#Create`- renders server create page
* `PATCH /api/channels/:server_id` `ServersController#Update`- renders server edit page
* `DELETE /api/channels/:server_id` `ServersController#Destroy`- deletes server
>
**`Channels`**
* `GET /api/channels/:server_id/:channel_id` `ChannelsController#Show`- renders channel and categories
* `CREATE /api/channels/:server_id/:channel_id` `ChannelsController#Create`- renders channel create page
* `PATCH /api/channels/:server_id/:channel_id` `ChannelsController#Update`- renders channel edit page
* `DELETE /api/channels/:server_id/:channel_id` `ChannelsController#Destroy`- deletes channel
>
**`Messages`**
* `GET /api/channels/@me/:message_id` `MessagesController#Show`- renders messages preview of direct messages
* `CREATE /api/channels/@me/:message_id` `MessagesController#Create`- renders message form to chosen member
* `PATCH /api/channels/@me/:message_id` `MessagesController#Update`- should I allow editing on messages? 🤔
* `DELETE /api/channels/@me/:message_id` `MessagesController#Destroy`- deletes a message



