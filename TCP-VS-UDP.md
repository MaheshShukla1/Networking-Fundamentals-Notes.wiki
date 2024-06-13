TCP vs UDP:- Chosing your internet protocol route.

Introduction to TCP and UDP:- Tcp(Transmission control protocol) and UDP(User Datagram protocol are like different route in a trip where tcp is reliable
but slower, and UDP is fast but less concerned about realiability.
* Understanding TCP (Transmission control protocol)
* Reliable communication:- Tcp ensures data arrive in order and without error through error checking, sequencing and flow control.
* Reliable communication:- Establishes a dedicated making a phone call.
* Error-Checking:- uses checksum for error detection ask for data to be resent if errors occur.
* Sequencing:- order data packet to prevent jumbled information.
* Flow control:- Adjust data transmission rate based on network conditions to avoid congestion.
* Three-Way handshake:- connection with SYN, SYN-ACK and ACK sequence.

## Understanding UDP(User Datagram protocol)
* speedy transmission:- UDP prioritizes speed over reliability, make it faster than tcp.
* Connection less:- Does not establish a dedicated connection before sending data, leading to rapid transmission.
* No error correction:- does not perform error checking or ask where occasional data loss is accaptable.

## where to use TCP & UDP
* TCP(Reliable):- Ideal for application requiring data delivery, such as emails, web pages, and file transfer.
* UDP(Fast):- Suitable for application where speed is crucial, like live streaming, gaming and real time communication.
* TCP/UDP Ports:- direction data to the right destination.

## Introduction to ports
* Ports:- Ports are like doors on network devices that specify, which application is sending or receiving data.
* Port number ranges
** Well-known ports(0-1023):- Associated with common protocols like HTTP(port 80) and FTP (port 21), managed by IANA.
** Registered ports(1024-49151):- Used by less common but still recognized application.
** Dynamic/private port (49152-65535):- Temporary port used by dynamically for communication.

## Conclusion The role of TCP and UDP in networks
* TCP and UDP are essentials protocol with distinct characteristics.


