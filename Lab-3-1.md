# Lab 3-1 - ARP Observation

## Goals: 
Understand how ARP is used between hosts on a LAN,
Recognize the basic flow of ARP,
Identify the role of broadcasts with ARP

## Notes in a GitHub: 

**A brief (one-sentence) summary describing what you did in the lab.**
> We cleared the old ARP commands and made sure there were none left before pinging the gateway, and another computer, and tried to ping Google but it didn't work since it isn't in the LAN

**Any commands or instructions that you found useful and will need to use again in the future.**
> adding Sudo for a command really helps! sudo arp -d 192.168.3.193.  

> ip route show (default gateway command) 192.168.3.250 (The default gateway)

> **The address resolution protocol**, or ARP, connects an always-changing IP address to a fixed media access (MAC) address. A directory holds a detailed map of both IP addresses and MAC addresses.

> Use arp in Wireshark to filter it out

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.**
> ARP only works on LAN and in Layer two. It will not be able to catch google since it is out of LAN

## Things to Consider:
**Make sure to document among other things, how to dump your arp cache in Linux (see videos from module 2) in Linux.  Make sure to reflect on this exercise as well.**
> 


**If you have administrator access to a Windows 10 system, can you figure out how to install Wireshark, dump your arp cache, and capture the associated arp traffic to and from your default gateway?  You will likely need to do this in follow on networking classes or in the likely event that you get a Windows VM in near future.**
> 

