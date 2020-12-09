**This is not an official REST API documentation for Hiven**


# Rest API Docs

Taken from [here](https://github.com/FrostbyteSpace/easyhiven.js/blob/main/TODO.md) and [here](https://github.com/hivenapp/hiven.js/tree/master/lib)

# Basics

Endpoint: https://api.hiven.io/v1  
These endpoints are not tested yet. I will start testing them and getting their return values soon.

## Headers
The authorization header is set to your token

Example:
```json
{
  "headers": {
    "Authentication": "YourTokenHere"
  },
  "body": {
    // JSON data to send
  }
}
```

**Note**: If the authentication token is a bot token, prefix it with `Bot ` like this token:  
`Bot BOT_TOKEN`

# TODO
Add return format stuff (what does each endpoint return?)

# API

## Houses

### Create A House
Endpoint: `/houses`  
Method: `POST`  

Body:
```json
{
  "name": "string",
  "icon": "string base64 encoded image"
}
```
- name: string
- icon: base64


### Delete a house
Endpoint: `/houses/:id`  
Method: `DELETE`  

### Edit A House
Endpoint: `/houses/:id`  
Method: `PATCH`  

Body:
```json
{
  "name": "string",
  "icon": "string base64 encoded image"
}
```

- name: string
- icon: base64

### Add An Entity (Only Category)
Endpoint: `/houses/:id/entities`  
Method: `POST`  

Body:
```json
{
  "name": "string",
  "type": int
}
```
Int codes for `type`:
1 - Category


- name: string
- type: int 
    - 1: Category


### Delete A Category
Endpoint: `/houses/:id/entities/:id`  
Method: `DELETE`  

Body: `Body must be empty`

### Create A House Invite
Endpoint: `/houses/:id/invites`  
Method: `POST`  

Body:
```json
{
  "max_uses": int,
  "max_age": int
}
```
`max_uses`: Set the number of times an invite can be used  
`max_age`: Set the duration in milliseconds that the invite is valid for.  
Set either as `null` to set them as infinite  
 
- max_uses: int
- max_age: int (most likely unix time but not sure)

### Fetch An Invite
Endpoint: `/invites/:code`  
Method: `GET`  

### Use An Invite
Endpoint: `/invites/:code`  
Method: `POST`  

## Rooms
### Create A Room
Endpoint: `/houses/:id/rooms`  
Method: `POST`  

Body:
```json
{
  "name": "string",
  "parent_entity_id": "string"
}
```


- name: string
- parent_entity_id?(category/house): string


### Delete A Room
Endpoint: `/houses/:id/rooms/:id`  
Method: `DELETE`  

### POST /rooms/:id/typing 
starts typing in a room

### POST /rooms/:id/call 
start a call

### POST /rooms/:id/call/decline
decline a call 

### PUT /rooms/:id/recipients/:id
adds a user to a group DM

## messages
### POST /rooms/:id/media_messages
creates an attachment message 
- form { file: named file }
### POST /rooms/:id/messages 
creates a text message 
- content: string
### DELETE /rooms/:id/messages/:id 
deletes a message
### PATCH /rooms/:id/messages/:id 
edits a message 
- content: string
### GET /rooms/:id/messages 
gets messages from a room  
- ?before=id (Query string param)
### DELETE /houses/:id/rooms/:id/messages/:id 
deletes a house message
### POST /rooms/:id/messages/:id/ack 
mark as read, probably
ack = short for acknowledge? 

## Users
### GET /users/:@username 
gets an account
### GET /relationships/:id/mutual-friends 
gets your mutual friends with an account

## \@me
### PATCH /users/@me 
edits your account 
- bio: string
- name: string
- icon: base64?
- header: base64?
- location: string
- website: string
### GET /users/@me 
gets your account
### GET /streams/@me/mentions 
gets your mentions
### GET /streams/@me/feed 
gets your feed
### POST /users/@me/rooms 
adds a DM room 
- recipient: string
### POST /users/@me/rooms 
adds a group DM room 
- recipients: string[]
### DELETE /users/@me/houses/:id 
leaves a house
### DELETE /users/@me/rooms/:id 
leaves a group DM
### DELETE /relationships/@me/friends/:id 
unfriends someone
### GET /relationships/@me/friends 
get your friends
### POST /relationships/@me/friend-requests 
sends a friend request to someone 
- user_id: string
### DELETE /relationships/@me/friend-requests/:id 
cancels a friend request
### GET /relationships/@me/friend-requests 
get your current friend requests
### PUT /relationships/@me/blocked/:id 
blocks a user
### DELETE /relationships/@me/blocked/:id 
unblocks a user
### PUT relationships/@me/restricted/:id 
restricts a user
### DELETE relationships/@me/restricted/:id 
unrestricts a user?
### PUT /users/@me/settings/room_overrides/:id 
changes room settings
- notification_preference: int
    - 0: all
    - 1: mentions
    - 2: none




# Resources Used
[add resources used]
