- Address Resolution Protocol

- Only works on LAN

- MAC addresses are unique to LAN(Can't know unless you're in the LAN)

- Ethernet is a protocol not a cable

- We're looking at the signals

- When 2 computers try to communicate through ethernet its called a collision

- On the LAN you need to know source and destination address to communicate

- Ethernet header is always going to be 14 bytes until things are added (6, 6, 2)

- OUI is Organization Unit Identifier

- Ethernet Type field allows multiple protocols to be used at the same time

- 0x0800 = IPv4 0x86DD = IPv6 0x0806 = ARP

- ARP order of request: 1) 2 nodes wanting to communicate 2)decides whether its local or not 3) if local broadcast out 4)go out to other LAN

- ARP was not made for IPv6

- ARP cache is saved ARP requests and replies. Much faster than requesting each time. Can clear out after not being used for a while

-