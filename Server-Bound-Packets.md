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