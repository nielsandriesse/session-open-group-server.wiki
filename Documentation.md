All endpoints return the status code in the response body because that's the only way to propagate the status code back to the client when using onion requests.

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

Response:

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

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Store a file on the server.

Expected body:

```
{
    file: String // base64 encoded data
}
```

Response:

```
{
    status_code: u16
}
```

### GET /files/:file_id

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get a file from the server.

Response:

```
{
    status_code: u16,
    result: String // base64 encoded data
}
```

### GET /group_image

| Authorization | None     |
| Room Header   | Required |
| ------------- | -------- |

Returns the group's image.

Response:

```
{
    status_code: u16,
    result: String // base64 encoded data
}
```

### GET /auth_token_challenge?public_key=string

| Authorization | None     |
| Room Header   | Required |
| ------------- | -------- |

Get an auth token challenge. The requesting user generates a symmetric key from the ephemeral public key returned by the server and their private key, which can be used to decrypt the ciphertext and get the auth token.

Response:

```
{
    ciphertext: String, // base64 encoded data
    ephemeral_public_key: String // base64 encoded data
}
```

### POST /claim_auth_token

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Claim the auth token in the `Authorization` header.

Expected body:

```
{
    public_key: String
}
```

Response:

```
{
    status_code: u16
}
```

### DELETE /auth_token

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Delete the auth token in the `Authorization` header.

Response:

```
{
    status_code: u16
}
```

### POST /messages

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Store the given message on the server.

Expected body:

```
{
    public_key: Option<String>, // the public key of the sender
    timestamp: i64, // the sent timestamp of the message
    data: String, // the serialized protobuf
    signature: String // the base64 encoded message signature
}
```

Response:

```
{
    status_code: u16
    message: {
        server_id: String,
        public_key: Option<String>
        timestamp: i64
        data: String
        signature: String
    }
}
```

### GET /messages?from_server_id=i64&limit=u16

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get messages from the server. If `from_server_id` is set only messages stored after that server ID are returned (limited to a maximum of 256 messages). Otherwise, if `limit` is set, the last `limit` messages stored on the server are returned (limited to a maximum of 256 messages).

Response:

```
{
    status_code: u16,
    messages: [
        {
            server_id: String,
            public_key: Option<String>, // the public key of the sender
            timestamp: i64, // the sent timestamp of the message
            data: String, // the serialized protobuf
            signature: String // the base64 encoded message signature
        },
        ...
    ]
}
```

### DELETE /messages/:message_id

| Authorization | Basic OR Moderator |
| Room Header   | Required           |
| ------------- | ------------------ |

Delete the message with the given ID from the server. The requesting user must either be the sender of the message or have moderation permission.

Response:

```
{
    status_code: u16
}
```

### GET /deleted_messages?from_server_id=i64&limit=u16

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get deleted messages from the server. If `from_server_id` is set only deletions that happened after that server ID are returned (limited to a maximum of 256 deletions). Otherwise, if `limit` is set, the last `limit` deletions stored on the server are returned (limited to a maximum of 256 deletions).

Response:

```
{
    status_code: u16,
    ids: [ 0, 1, 2, ... ] // the server IDs of the deleted messages
}
```

### GET /moderators

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get the full list of moderators.

Response:

```
{
    status_code: u16,
    moderators: [ "public_key_0", "public_key_1", "public_key_2", ... ]
}
```

### POST /block_list

| Authorization | Moderator |
| Room Header   | Required  |
| ------------- | --------- |

Ban the given public key from the server.

Expected body:

```
{
    public_key: String
}
```

Response:

```
{
    status_code: u16
}
```

### DELETE /block_list/:public_key

| Authorization | Moderator |
| Room Header   | Required  |
| ------------- | --------- |

Unban the given public key from the server.

Response:

```
{
    status_code: u16
}
```

### GET /block_list

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get the full list of banned public_keys.

Response:

```
{
    status_code: u16,
    moderators: [ "public_key_0", "public_key_1", "public_key_2", ... ]
}
```

### GET /member_count

| Authorization | Basic    |
| Room Header   | Required |
| ------------- | -------- |

Get the member count for the given room.

Response:

```
{
    status_code: u16,
    member_count: usize
}
```