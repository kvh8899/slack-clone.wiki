API REST routes are as follows:

For user auth:
- login user:
 - POST /api/auth/login
- user signup:
 - POST /api/auth/signup

For Organizations:
- get all organizations that belong to a user:
 - GET /api/users/:userId/organizations
- Create a new organization:
 - POST /api/organizations
- Update an organization:
 - PATCH /api/organizations/:id/edit
- Delete an organization:
 - DELETE /api/organizations/:id/delete

For Channels:
- get channels of an org:
 - GET /api/organizations/:id/channels
- create a new channel in an org:
 - POST /api/organizations/:id/channels
- update a channel:
 - PATCH /api/channels/:channelId/edit
- delete a channel:
 - DELETE /api/channel/:channelId/edit

For Search:
- search for users:
 - GET /api/users/search
- search for orgs:
 - GET /api/organizations/search

For Messages:
- get all messages for a channel:
 - GET /api/channels/:channelId/messages
- post a message to a channel:
 - POST /api/channels/:channelId/messages

For Direct Messages:
- get all direct message channel for a user:
 - GET /api/users/:userId/dms
- create a direct message channel for a user:
 - POST /api/:userId/:otherId/dms



