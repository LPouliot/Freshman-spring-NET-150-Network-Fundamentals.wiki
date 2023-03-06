## Chapter One: INTRODUCTION TO COMPUTER NETWORKS

## [Chapter Link](https://champlain.instructure.com/courses/2027978/files/255253319?module_item_id=94869185)

Key Terms:

* **local area network (LAN):** which is a network of users that share computer resources in a
limited area.
* **protocol:** The networking protocol is the set of rules established for
users to exchange information.
* **topology:** The topology is the network architecture used to
interconnect the networking equipment. 
* **Token Ring topology:**  In this topology, a “token” (shown as a T) is placed in the data channel and circulates around the ring, hence the name Token Ring
* **token passing:** If a user wants to transmit, the computer waits until it has control of the token.
* **IEEE:** 802.5 Token-Ring Network standard, https://www.ieee.org/ 
* **deterministic:** A Token Ring network is a deterministic network, meaning each station connected to the network is ensured access for transmission of its messages at regular or fixed time intervals.
* **Token Ring hub:**  Attach all the computers to a central Token Ring hub. Such a device manages the passing of the token rather than relying on individual computers to pass it, which improves the reliability of the network. Ethernet technology has replaced this in almost all modern computer
networks.
* **bus topology:**  The computers share the media (coaxial cable) for data transmission

![Screenshot_20230130_101835](https://user-images.githubusercontent.com/113251856/215654430-3a5122ba-e337-422e-aefb-bab70f7955e5.png)

* **ThinNet:** A coaxial cable (called ThinNet) is looped through each networking device to facilitate data transfer.
* **star topology:** The most common networking topology in today’s LANs where all networking devices connect to a central switch or hub

![Screenshot_20230130_101927](https://user-images.githubusercontent.com/113251856/215654553-d4d67ac9-9af3-4723-a458-b3f94134dc2c.png)

* **hub:** Broadcasts the data it receives to all devices connected to its ports
* **multiport repeater:** Another name for a hub
* **broadcast:** Transmission of data by a hub to all devices connected to its ports
* **switch:** Forwards a frame it receives directly out the port associated with its destination address 
* **ports:** The physical input/ output interfaces to the networking hardware
* **mesh topology:** All networking devices are directly connected to each other

![Screenshot_20230130_102339](https://user-images.githubusercontent.com/113251856/215655101-0918540c-4bd6-4250-9507-870fefb3d343.png)


* **OSI:** Open system interconnect 
* **OSI model:** The seven layers describing network functions

![Screenshot_20230130_102458](https://user-images.githubusercontent.com/113251856/215655239-5ca51306-a649-43ce-85e5-feb3dadf05c0.png)

* **physical layer:**  Provides the electrical and mechanical connection to the network
* **data link layer:** Handles error recovery, flow control (synchronization), and sequencing
* **network layer:** Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information
* **transport layer:** Is concerned with message integrity between source and destination
* **session layer:** Provides the control functions necessary to establish, manage, and terminate the connections
* **presentation layer:** Accepts and structures the messages for the application
* **application layer:** Interacts with application programs that incorporate  a communication component such as your Internet browser and email
* **CSMA/CD:** The Ethernet LAN media access method, carrier sense multiple access with collision detection
* **frame:** Provides grouping of the information for transmission

![Screenshot_20230130_103837](https://user-images.githubusercontent.com/113251856/215657006-8bf0f88d-89f2-4521-831b-486bfe4e8e64.png)


* **network interface card:** The electronic hardware used to interface the computer to the network
* **(NIC):** Network Interface Card
* **MAC address:** A unique 6-byte address assigned by the vendor of the network interface card. Ex: 00:00:5e:00:53:af
* **Organizationally unique identifier:** The first 3 bytes of the MAC address that identifies the manufacturer of the network hardware
- **(OUI):** Organizationally unique identifier
* **Ethernet, physical, hardware, or adapter address:** Other names for the MAC address
* **ipconfig /all:** Enables the MAC address information to be displayed from the command prompt
* **IANA:** The agency that assigns IP addresses to computer networks
* **IP address:** Unique 32-bit address that identifies on which network the computer is located as well as differentiates the computer from all other devices on the same network
* **network number:** The portion of the IP address that defines which network the IP packet is originating from or being delivered to
* **host number:** The portion of the IP address that defines the location of the networking device connected to the network; also called the host address
* **host address:** Same as host number
* **ISP:** Internet service provider
* **private addresses:** IP addresses set aside for use in private intranets
* **intranet:** An internal network that provides file and resource sharing but is not accessed from the Internet
* **IP internetwork:** A network that uses IP addressing for identifying devices connected to the network
* **TCP/IP:** Transmission Control Protocol/Internet Protocol, the protocol suite used for internetworks such as the Internet
* **wired network:** Uses cables and connectors to establish the network connection
* **wireless network:** Uses radio signals to establish the network connection
* **Wi-Fi:** Wi-Fi Alliance—an organization that tests and certifies wireless equipment for compliance with the 802.11x standards
* **wireless router:** Device used to interconnect wireless networking devices and give access to wired devices and establish the broadband Internet connection to the ISP
* **range extender:** Device that relays the wireless signals from an access point or wireless router into areas with a weak signal or no signal at all
* **hotspots:** A limited geographic area that provides wireless access for the public
* **Service Set Identifier:**  Name that is used to identify your wireless network and is used by your access point or wireless router to establish an association
* **(SSID):** Service Set Identifier
* **firewall protection:** Used to prevent unauthorized access to your network
* **Stateful Packet Inspection:** Type of firewall that inspects incoming data packets to make sure they correspond to an outgoing request
* **(SPI):** Stateful Packet Inspection
* **virtual private network:** Establishes a secure network connection and is a way to protect your LAN’s data from being observed by outsiders
* **(VPN):** Virtual private network
* **Network Address Translation:** Translates the private IP address to a public address for routing over the Internet
* **(NAT):** Network Address Translation
* **overloading:** Where NAT translates the home network’s private IP addresses to a single public IP address
* **Port Address Translation:** A port number is tracked with the client computer’s private address when translating to a public address
* **(PAT):** Port Address Translation
* **CAT6 (category 6):** Twisted-pair cables capable of carrying up to 1000Mbps (1 gigabit) of data up to a length of 100 meters
* **RJ-45:**  The 8-pin modular connector used with CAT6/5e/5 cable
* **Mbps:** Megabitsper second 

![Screenshot_20230130_110711](https://user-images.githubusercontent.com/113251856/215660517-34f37744-c936-4a9b-a0c4-d9cc7cc8dc3d.png)

* **numerics:** A numerical representation. Ex: 10Base2 
* **ports:** The interface for the networking devices
* **crossover:** Transmit and receive signal pairs are crossed to properly align the transmit signal on one device with the received signal on the other device
* **straight-through:** Transmit and receive signal pairs are aligned end-to-end
* **uplink port:** Allows the connection of a switch to another r switch without having to use a crossover cable

![Screenshot_20230130_111107](https://user-images.githubusercontent.com/113251856/215660986-575deb6e-857d-4234-98dc-f684a561433a.png)

* **link light:** Indicates that the transmit and receive pairs are properly aligned
* **link integrity test:** Protocol used to verify that a communication link between two Ethernet devices has been established
* **link pulses:** Sent by each of the connected devices via the twisted-pair cables when data is not being transmitted to indicate that the link is still up
* **ping:** Commandused to test that a device on the network is reachable
* **Internet Control Message Protocol:** The ICMP protocol verifies that messages are being delivered.
* **(ICMP):** Internet Control Message Protocol
* **ipconfig:** Commandused to display the computer’s address

Summary:

This chapter introduced the basic concepts of computer networking. The technologies and techniques for assembling a computer network using the Ethernet protocol have been presented. The student should now understand the following major
topics:
> The various LAN topologies

> The concept of CSMA/CD in the Ethernet protocol

> The structure of the Ethernet frame

> The purpose of the network interface card

> The purpose of the MAC address

> How to determine the MAC address for a computer

> The purpose and structure of the IP address

> The concept of private IP addresses

> The OSI Model

> The network topologies and technologies used to implement twisted-pair computer networks

> How to configure and verify a computer’s IP address

> How to configure a home network and an office LAN

> The purpose of the link light

> The purpose of using ping to test a network connection
