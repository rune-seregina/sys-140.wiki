# 10/23/23
## Networking
1) Physical layer: data
2) MAC addresses
^ LAN
3) IP addresses
^ WAN

## Topologies:
#### bus topology: one line with computers connecting to the line
* simple but doesnt allow for simultaneous transmission
#### ring topology: computers connected to a server
* computers get turns being able to send signals, often innefficient 
#### mesh topology: every computer is connected to every computer
* high maintanance, complicated, but extremely connected and fault tolerant
#### star topology:  every computer connected to a center node
* still a lot of cabling, one failing point

backbone devices: the most stressed, many algorithms

![image](https://github.com/rune-seregina/sys-140/assets/143445394/4a4d0eb4-3679-4a3f-9e6f-74a56924c38b)
![image](https://github.com/rune-seregina/sys-140/assets/143445394/064e1a18-acbb-4cf7-a183-2e5d46117dd9)

# 10/26/23
## DNS
* DNS database: general-purpose, distributed, hierarchical, replicated database 
![image](https://github.com/rune-seregina/sys-140/assets/143445394/5955dc62-ca39-46d0-9680-f7192d145b51) <br></br>
* static IP address: assigned by admin or provider (based upon hardware, physical port or MAC address). usually servers or special hardware
* dynamic IP address: constantly changes every time we connect to prevent conflicts/problems
* DHCP: dynamic host configuration protocol, in charge of assigning dynamic IP addresses. gives IP addresses per "lease time" that must be renewed

# 11/2/2023
* Application layer: requesting a webpage (http, http request) followed by:
* Transport layer: TCP connection on transport layer
* Network layer: IP protocol (synchronization request)
* Data Link layer: (ethernet, MAC address)
* SYN (synchronization) ACK (acknowledgment) --> 3 way handshake (client, server, second side)