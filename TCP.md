- Transport Control Protocol

- Knows that it works (reliable)

- Uses best effort delivery (layer 4 - transport)

- Server might change packet

- TCP uses IP to carry messages to transfer data

- TCP has connection orientation(first request a connection to a destination), point-to-point communication(exactly 2 data points), complete reliability, full duplex communication(allows data to travel in either direction at the same time)

- TCP headers are 32 bits and ports for destination and source are both 16 bits

- Sequence number is full 32 bits 

- Acknowledgement numbers are full 32 bits

- Flags are set by a 1 if there isn't a 1 it's not set and showing a 0

- Flags include URG, ACK, PSH, RST, SYN, FIN

- TCP 3-way Handshake

- Reliability Connection Startup (allows two applications to reliably start communicating)

- Each side sends control message that specifies an initial buffer size

- 3-way exchange is necessary and sufficient

- Window size

- Connection termination - server sets buffers

- Graceful shutdowns is when both sides agree to shutdown

- FIN flag is used to close connection

- FIN + ACK = shutdown

- RES stops half way through

- Requires both ends to generate a random 32 bit sequence number

- The 32 bit random number is the initial sequence for that direction

- Random Numbers prevent people guessing and stealing the session

- FIN/ACK packets will always increase the sequence number by 1

- Every time a system sends a packet with data the SEQ# it's going to increment by previous bytes in session

- Acknowledgement numbers indicates what has been received

- Two key requirements are reliability and data flow control
