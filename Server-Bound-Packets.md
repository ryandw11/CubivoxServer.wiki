# Gameplay
## Connect
Packet ID: 0x00  
| Field | Type | Notes |
| --- | --- | --- |
| Protocol Version | Int16 (Short) | The protocol version of the client.|
| Username | String (25) | The username of the player.|
| UUID | UUID | The UUID of the player.|

## Reserved (Disconnect)
Packet ID: 0x01

## Send Player Position
Packet ID: 0x02  
| Field | Type | Notes |
| --- | --- | --- |
| x | Double | X position |
| y | Double | y position |
| z | Double | z position |

## Break Block
Packet ID: 0x03  
| Field | Type | Notes |
| --- | --- | --- |
| x | Int | Block X position |
| y | Int | Block y position |
| z | Int | Block z position |

## Place Block
Packet ID: 0x04  
| Field | Type | Notes |
| --- | --- | --- |
| type | Short | Block Type |
| x | Int | Block X position |
| y | Int | Block y position |
| z | Int | Block z position |

## Server Transport Packet
Packet ID: 0x05  
| Field | Type | Notes |
| --- | --- | --- |
| keyLength | Short | The length of the controller key. |
| controllerKey | String | The controller key of the transport in string format. |
| dataSize | Int | The size of the data being transported (limited to 1MB) |
| data | TransportFormat | The data in the transport format. |