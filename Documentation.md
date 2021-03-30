## Endpoints

### GET /rooms/:room_id

| Authorization | None |
| ------------- | ---- |

Returns information about the room with the given ID.

Response:

```
{
    status_code: u16,
    room: {
        id: String,
        name: String,
        image_id: Option<String>
    }
}
```

### GET /rooms

| Authorization | None |
| ------------- | ---- |

Returns a list of all rooms on the server.

```
{
    status_code: u16,
    rooms: [
        {
            id: String,
            name: String,
            image_id: Option<String>
        },
        ...
    ]
}
```

### POST /files

| Authorization | Basic |
| ------------- | ----- |

Store a file on the server.

Expected body:

```
{
    file: String // base64 encoded data
}
```

### GET /files/:file_id

| Authorization | Basic |
| ------------- | ----- |

Get a file from the server.

Response:

```
{
    status_code: u16,
    result: String // base64 encoded data
}
```

### GET /group_image

| Authorization | None |
| ------------- | ---- |

Returns the group's image.

Response:

```
{
    status_code: u16,
    result: String // base64 encoded data
}
```

### GET /auth_token_challenge

| Authorization | None |
| ------------- | ---- |

Get an auth token challenge. The requesting user generates a symmetric key from the ephemeral public key returned by the server and their private key, which can be used to decrypt the ciphertext and get the auth token.

Response:

```
{
    ciphertext: String, // base64 encoded data
    ephemeral_public_key: String // base64 encoded data
}
```

### POST /claim_auth_token

| Authorization | Basic |
| ------------- | ----- |

Claim the auth token in the `Authorization` header.

Expected body:

```
{
    public_key: String
}
```

### DELETE /auth_token

| Authorization | Basic |
| ------------- | ----- |

Delete the auth token in the `Authorization` header.

### POST /messages

| Authorization | Basic |
| ------------- | ----- |

Store the given message on the server.

Expected body:

```
{
    pub public_key: Option<String>, // the public key of the sender
    pub timestamp: i64, // the sent timestamp of the message
    pub data: String, // the serialized protobuf
    pub signature: String, // the base64 encoded message signature
}
```

### GET /messages?from_server_id=i64&limit=u16

| Authorization | Basic |
| ------------- | ----- |

Get messages from the server. If `from_server_id` is set only messages stored after that server ID are returned (limited to a maximum of 256 messages). Otherwise, if `limit` is set, the last `limit` messages stored on the server are returned (limited to a maximum of 256 messages).

### DELETE /messages/:message_id

| Authorization | Basic OR Moderator |
| ------------- | ------------------ |

Delete the message with the given ID from the server. The requesting user must either be the sender of the message or have moderation permission.

### GET /deleted_messages?from_server_id=i64&limit=u16

| Authorization | Basic |
| ------------- | ----- |

Get deleted messages from the server. If `from_server_id` is set only deletions that happened after that server ID are returned (limited to a maximum of 256 deletions). Otherwise, if `limit` is set, the last `limit` deletions stored on the server are returned (limited to a maximum of 256 deletions).

### GET /moderators

| Authorization | Basic |
| ------------- | ----- |

Get the full list of moderators.