**This is not an official REST API documentation for Hiven**  

# Rest API Docs
The unofficial Hiven Rest API documentation  
I will start testing them and getting their return values soon

## Basics
Endpoint: `https://api.hiven.io/v1`  

### Headers
The `Authorization` header is set to your (or your bot's) token

Example:
```json
{
  "headers": {
    "Authentication": "YourTokenHere"
  },
  "body": {
  }
}
```

**Note**: If the authentication token is a bot token, prefix it with `Bot ` like this token:  
`Bot BOT_TOKEN`


# Houses

### Create A House
Endpoint: `/houses`  
Method: `POST`  

Send:
| value | type | description |
| --- | --- | --- |
| `name` | `string` | Set the name of the house |
| ?`icon` | `string` | Base64 encoded image |

Example:
```json
{
  "name": "Insberr's House",
  "icon": "aW1hZ2U="
}
```

Returns:
| vlaue | type | description | possible values |
| --- | --- | --- | --- |
| `?` | `?` | ? | ? |


### Delete a house
Endpoint: `/houses/:id`  
Method: `DELETE`  

Returns:
| vlaue | type | description | possible values |
| --- | --- | --- | --- |
| `?` | `?` | ? | ? |


### Edit A House
Endpoint: `/houses/:id`  
Method: `PATCH`  

Send:
| value | type | description |
| --- | --- | --- |
| ?`name` | `string` | Change the name of the house |
| ?`icon` | `string` | Base64 encoded image |

Example:
```json
{
  "name": "Insberr's Chat House",
  "icon": "aW1hZ2U="
}
```

Returns:
| vlaue | type | description | possible values |
| --- | --- | --- | --- |
| `?` | `?` | ? | ? |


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

### Get Your Account
Endpoint: `/users/@me`  
Method: `GET`  

Returns:
| value | type | description | possible values |
| --- | --- | --- | --- |
| `id` | `string` | Your user ID | |
| `name` | `string` | Your Name (I think It's the display name) | |
| `username` | `string` | Your handle (@) | |
| `icon` | `string` | Your profile picture (I think its the image name) | |
| `header` | `string` | Your profile banner | |
| `user_flags` | `int` | User flags (Not sure what these are yet) | `0`- likely normal user |
| `bot` | `bool` | If you're a bot | |
| `location` | `string` | Your location (set on your profile) | |
| `website` | `string` | Your website | |
| `bio` | `string` | Your profile bio | |
| `email` | `string` | Your email | |
| `email_verified` | `bool` | Is your email verified | |
| `mfa_enabled` | `bool` | Not sure what this is yet | |

Example:
```json
{
  "success": true,
  "data": {
    "id": "180209587218018563",
    "name": "Insberr",
    "username": "insberr",
    "icon": "c85c66ceaa5cef0a5828aca83982d2b891c7bffe.png",
    "header": "0c9e5f01e82bff9dacefddc35b31827287fd5300.png",
    "user_flags": 0,
    "bot": false,
    "location": "Washington State, USA",
    "website": "https://insberr.github.io",
    "bio": "Hi I’m Insberr. I am a programmer, game developer (sort of), youtuber, and a bored person who should find something to do.\nI mainly program using nodejs, and I’m learning V\n```js\nvar socials = {\n  Twitter: '@insberr',\n  GitHub: 'insberr' \n}\n```",
    "email": "jonahmatteson@gmail.com",
    "email_verified": true,
    "mfa_enabled": false
  }
}
```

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
- [FrostbyteSpace's API findings](https://github.com/FrostbyteSpace/easyhiven.js/blob/main/TODO.md)
- The [hiven.js](https://github.com/hivenapp/hiven.js/tree/master/lib) JavaScript module
