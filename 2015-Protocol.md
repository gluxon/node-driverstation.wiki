The new 2015 Driver Station protocol is still UDP based. However, more 2 types of packets exist now.

## Client to roboRIO

### General Packet
Sends to port: 1110  
Length: 6 bytes (Appears to be with Example Java Project)  
Sent every: 0.02s (50 Hz)  
Bytes:
 - 1-2: Ping
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Control byte
    - `00` when Driver Stations starts. Probably means disabled.
    - `04` during TeleOperated.
    - `06` during Autonomous.
    - `05` during Test.

### roboRIO Reboot Finished Response Packet
Sent once after a roboRIO reboot finished packet. Sent twice during testing.  
Length: 27 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Ping
 - 14-27: ASCII timezone (`EST5EDT` during testing)

## roboRIO Packet to Client

### General Packet
Sends to port: 1150  
Length: 8 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Pong
 - 3: Unknown. Equal to `01` in tested conditions.
 - 4: Echo/confirmation of control byte.

### roboRIO Reboot Finished Packet
Sent once after a reboot  
Length: 18 bytes (Appears to be with Example Java Project)  
Bytes:
 - 1-2: Pong
 - 3: Unknown. Equal to `01` in tested conditions.