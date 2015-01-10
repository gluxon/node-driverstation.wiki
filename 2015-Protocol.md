The new 2015 Driver Station protocol is still UDP based. However, more 2 types of packets exist now.

## General Client to roboRIO Packet
Sends to port: 1110  
Length: 48 bytes (Appears to be with Example Java Project)  
Sent every: 0.02s (50 Hz)  
Bytes:
 - 1-2: Ping
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Appears to be the control byte. `00` when Driver Stations starts. `04` when enabled. Becomes `00` when disabled.

## General roboRIO Packet to Client
Sends to port: 1150  
Length: 60 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Pong
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Echo/confirmation of control byte.