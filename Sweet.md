## Operation
Sweet is a custom binary protocol that operates over a plain `TLSv1.2` or `TLSv1.3` socket at `api.yamka.app:1746`. It is also a full-duplex protocol, meaning that both the client and the server may send data at any time as long as the connection is alive, which is useful for event delivery by the server.

## Data types
| Notation             | Description                                                                                            |
|----------------------|--------------------------------------------------------------------------------------------------------|
| `Int(size)`          | Unsigned big-endian integer encoded using `size` bytes                                                 |
| `Bool`               | `Int(1)`. 0 means `False`, 1 - 255 means `True`                                                        |
| `Bin(size)`          | Byte array of length `size`                                                                            |
| `Bin`                | Byte array prefixed with an `Int(2)` specifying the byte count                                         |
| `Color`              | `Bin(4)`. Bytes in the array specify R, G, B and A values                                              |
| `Str`                | UTF-8 encoded string prefixed with an `Int(2)` specifying the length of the encoded data               |
| `List(type, sz_len)` | Array of consecutive values of type `type` prefixed with an `Int(sz_len)` specifying the element count |
| `Perms`              | `Bin(8)`, where each pair of bits corresponds to a permission state                                    |
| `Enum(size)`         | `Int(size)`, where all or some of the possible values are mapped to a literal                          |
| `Entity`             | Entity of any type. Refer to [[Sweet Entities]]                                                        |
| `Entity(type)`       | Entity of type `type`. The `Type` field of the encoded entity itself is not truncated                  |

## Packets
A TLS connection is just a byte stream that is sent over the Internet encrypted. Sweet divides that byte stream into packets - medium-sized chunks of data that tell the server or the client what to do. Each packet encodes one major operation based on its `type` field. For example, a `LogIn` packet is used to acquire an access token with specific permissions, a `SignUp` packet is used to create a user account, etc.

Each packet is started with the **compression header**:
| Name         | Type     | Description                                       |
|--------------|----------|---------------------------------------------------|
| `Compressed` | `Bool`   | Indicates whether the packet is compressed or not |
| `DataLen`    | `Int(3)` | Length of data following this header              |

Subsequent data in the packet is either not compressed at all or compressed using `gzip` as specified by the `Compressed` field of the compression header. This data is called **packet data**, which is not to be confused with packet payload. Packet data starts with a **data header**:
| Name         | Type      | Description                                                                      |
|--------------|-----------|----------------------------------------------------------------------------------|
| `Type`       | `Enum(1)` | Describes the type of the packet payload and how it should be parsed             |
| `Seq`        | `Int(4)`  | Sequential packet ID. Should be incremented with each sent packet and start at 1 |
| `Rep`        | `Int(4)`  | `Seq` of the packet the sender replies to, 0 if none                             |
| `Captcha`    | `Str`     | Captcha verification string. **Only present in client-to-server packets**        |

The rest of packet data is called **packet payload** and should be encoded and decoded according to the `Type` field of the data header.

## State
A session (connection) may be in one of four states:
  - `AwaitingIdentification` is the initial state. The server waits for an `Identification` packet
  - `AwaitingAuth`. The server waits for an `AccessToken` packet
  - `AwaitingMfa`. The server waits for an `MfaToken` packet after a `LogIn` packet
  - `Normal`. Authentication is complete and all operations can now be used

The state is not explicitly stated anywhere, it is instead implied by the server's responses

## Packet types

### `Status`
**`Type` value**: 4\
**Description**: used by the server to inform the client about the status of an operation
| Name      | Type      | Description                        |
|-----------|-----------|------------------------------------|
| `Code`    | `Enum(1)` | Machine-readable status code       |
| `Message` | `Str`     | Human-readable explanation message |

Possible `Code` values:
| Code | Meaning                                                                                              |
|------|------------------------------------------------------------------------------------------------------|
| 1    | The `Ver` field sent by the client in an `Identification` packet is outdated and no longer supported |
| 2    | The connection is in an invalid state                                                                |
| 3    | `LogIn` error (invalid email, invalid password, etc.)                                                |
| 4    | `LogIn` notice that 2FA is enabled and an `MfaToken` must be sent to complete authentication         |
| 5    | `SignUp` success                                                                                     |
| 6    | `SignUp` error (taken email, insecure password, etc.)                                                |
| 7    | Rate limiting                                                                                        |
| 8    | `EntityGet` error (invalid entity ID)                                                                |
| 9    | File the client wants to upload is too large (current limit is 128MiB)                               |
| 10   | Permission denied                                                                                    |
| 11   | `AccessToken` error (invalid access token)                                                           |
| 12   | `ContactManage` error (the user has not sent a friend request)                                       |
| 13   | `ContactManage` error (`Action` is inapplicable to `Type`)                                           |
| 14   | `Search` error (invalid username)                                                                    |
| 15   | Invalid entity                                                                                       |
| 16   | `EntityGet` error (a request had a pagination modifier that is not applicable to entity of type)     |
| 17   | `InviteResolve` error (invalid invite)                                                               |
| 18   | Internal server error                                                                                |
| 19   | Unknown packet type                                                                                  |
| 20   | `ContactManage` success (friend request sent)                                                        |
| 21   | Packet parsing error                                                                                 |
| 22   | Server's request to start uploading the file                                                         |
| 23   | Server's notice that the download stream has ended                                                   |
| 24   | Upload error (only one concurrent upload is allowed)                                                 |
| 25   | `EmailConfirm` error (invalid confirmation code)                                                     |
| 26   | Poll error                                                                                           |
| 27   | Key error                                                                                            |
| 28   | Invalid request                                                                                      |
| 29   | Too much data in an entity field                                                                     |
| 30   | `PasswordChange` or `MfaToggle` error (invalid credential)                                           |
| 31   | `PasswordChange` success                                                                             |
| 32   | `MfaToggle` success                                                                                  |



### `Identification`
**`Type` value**: 18\
**Description**: tells the server some protocol setup data\
**Outcomes**:
  - Server responds with status code 1
  - Session is now in the `AwaitingAuth` state

| Name   | Type              | Description                                                                                  |
|--------|-------------------|----------------------------------------------------------------------------------------------|
| `Ver`  | `Int(4)`          | Protocol version the client wants to use                                                     |
| `Comp` | `Bool`            | Whether the client supports compression. If `False`, the server never compresses its packets |



### `LogIn`
**`Type` value**: 1\
**Description**: acquires an access token that can then be stored and subsequently used to authenticate to the server using an `AccessToken` packet\
**Outcomes**:
  - Server responds with an `AccessToken` packet
  - Server responds with status code 3
  - Server responds with status code 4

| Name          | Type              | Description                       |
|---------------|-------------------|-----------------------------------|
| `Login`       | `Str`             | Email address of the user         |
| `Password`    | `Str`             | Password of the user              |
| `Permissions` | `List(Int(1), 1)` | Token permissions to be generated |
| `Agent`       | `Entity(Agent)`   | User agent entity                 |

Possible values of `Permissions` elements:
| Permission | Meaning                                       |
|------------|-----------------------------------------------|
| 0          | See profile                                   |
| 1          | See relationships                             |
| 2          | See groups                                    |
| 3          | See direct messages                           |
| 4          | Edit profile                                  |
| 5          | Edit relationships                            |
| 6          | Send group messages                           |
| 7          | Send direct messages                          |
| 8          | Receive group messages                        |
| 9          | Read group message history                    |
| 10         | Receive direct messages                       |
| 11         | Read direct message history                   |
| 12         | Delete group messages                         |
| 13         | Delete direct messages                        |
| 14         | Create groups                                 |
| 15         | Edit groups                                   |
| 16         | Delete groups                                 |
| 17         | Join groups                                   |
| 18         | Leave groups                                  |
| 19         | Ban members                                   |
| 20         | Kick members                                  |
| 21         | Manage roles                                  |
| 22         | Delete others' messages                       |
| 23         | Create polls                                  |
| 24         | Vote in polls                                 |
| 25         | -                                             |
| 26         | This token is a bot token                     |