The new 2015 Driver Station protocol is still UDP based.

## Client to roboRIO Packet
Sends to port: 1110  
Length: 48 bytes (Appears to be with Example Java Project)  
Sent every: 0.02s (50 Hz)  
Bytes:
 - 1-2: Ping

## roboRIO Packet to Client
Sends to port: 1150  
Length: 60 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Pong