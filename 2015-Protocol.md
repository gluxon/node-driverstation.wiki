The new 2015 Driver Station protocol is still UDP based. However, more 2 types of packets exist now.

## General Client to roboRIO Packet
Sends to port: 1110  
Length: 12 bytes (Appears to be with Example Java Project)  
Sent every: 0.02s (50 Hz)  
Bytes:
 - 1-2: Ping
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Control byte
    - `00` when Driver Stations starts. Probably means disabled.
    - `04` during TeleOperated.
    - `06` during Autonomous.
    - `05` during Test.

## General roboRIO Packet to Client
Sends to port: 1150  
Length: 8 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Pong
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Echo/confirmation of control byte.