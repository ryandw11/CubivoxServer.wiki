# Gameplay
## Connection Response
Packet ID: 0x01  
| Field | Type | Notes |
| --- | --- | --- |
| Data Size | Int | The number of bytes contained in the data field. |
| Data | JSON | The JSON containing necessary information about the initial connection. |
  
Data Format:
```json
{
  "name": "Server Name",
  "blocks": [],
  "players": []
}
```
`blocks` is the array of the block namespaces that are on the server (in string form). The namespace's position in the array signifies its int16 id that will be used by other packets.  
`players`: The JSON object of connected players. Players that connect to the server after this packet is sent will be received through the Player Connect Packet.  
  
Player JSON Format:
```json
{
  "username": "",
  "uuid": "",
  "x": 0.00,
  "y": 0.00,
  "z": 0.00
}
```

## Player Connect
Packet ID: 0x02 
| Field | Type | Notes |
| --- | --- | --- |
| Username | String (25) | The username of the player that connected to the server. |
| UUID | UUID | The UUID of the player. |
| X | Double | X position. |
| Y | Double | Y position. |
| Z | Double | Z position. |

## Player Position Update
Packet ID: 0x03  
| Field | Type | Notes |
| --- | --- | --- |
| UUID | UUID | The UUID of the player that moved. |
| X | Double | X position. |
| Y | Double | Y position. |
| Z | Double | Z position. |

## Player Disconnect
Packet ID: 0x04  
| Field | Type | Notes |
| --- | --- | --- |
| UUID | UUID | The UUID of the player that disconnected. |

## Disconnect
Packet ID: 0x05  
| Field | Type | Notes |
| --- | --- | --- |
| Reason Length | UInt16 | The length of the reason string. |
| Reason | String | The reason for the sever disconnecting the client. |

## Break Voxel
Packet ID: 0x06  
| Field | Type | Notes |
| --- | --- | --- |
| x | Int | Block X position |
| y | Int | Block y position |
| z | Int | Block z position |

## Place Voxel
Packet ID: 0x07  
| Field | Type | Notes |
| --- | --- | --- |
| type | Short | Block Type |
| x | Int | Block X position |
| y | Int | Block y position |
| z | Int | Block z position |

## Load Chunk
Packet ID: 0x08  
| Field | Type | Notes |
| --- | --- | --- |
| x | Int | Chunk x position |
| y | Int | Chunk y position |
| z | Int | Chunk z position |
| Voxel Map Size | Short | Number of voxel types in the voxel chunk. |
| Voxel Map | Short[] | Maps the local chunk voxel id to the global id. The position of the short in the array denotes its local id. |
| Compressed Voxel List Size | Int | The size of the compressed voxel list. (Decompressed size is always 4096).|
| Voxel List | Byte[] | A compressed, contiguous array of bytes with each byte representing a voxel. |
  
If the chunk is already loaded, the client should update the existing chunk with the new data.
## Chat Message
Packet ID: 0x09
| Field | Type | Notes |
| --- | --- | --- |
| Type | Byte | The type of message. |
### System Message (0x0)
| Field | Type | Notes |
| --- | --- | --- |
| Message Length | Short | The length of the message. |
| Message | String | The message to display. |
### Player Message (0x1)
| Field | Type | Notes |
| --- | --- | --- |
| Display Name Length | byte | The length of the display name. |
| Display Name | String | The name to display. |
| Message Length | Short | The length of the message. |
| Message | String | The message to display. |