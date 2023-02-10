# Lab 4-2 - ARP Packet Tracer Lab

## Goals: 
Configure and observe a simple routed network.

Observe the Layer 2 header changes as a packet crosses a router

Recognize the role of the default gateway

## Notes in a GitHub: 

**A brief (one-sentence) summary describing what you did in the lab.**
> In this lab, we focused on making a routed network and making sure all of the devices were connected using a Multilayer Switch 

**Any commands or instructions that you found useful and will need to use again in the future.**
> Don't forget to double-check which IP address is being used. If it doesn't work check the other ones. Make sure the devices have the correct IP addresses 
 
**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.**
> There weren't too many issues except for the time I used the wrong IP address
> Had to take a few attempts to make the simulation work, just keep trying!

## Things to Consider:

**How do you set the gateway address on a workstation in Packet Tracer?**

> For a PC, choose the Config tab and then choose 'Settings' in the left-hand menu. You can enter the gateway IP in the 'Gateway' field (make sure the 'Static' button above it is selected)

**How do you set the IP and subnet mask on different interfaces of a multilayer switch?**

> PC is connected to on the multilayer switch to match the gateway IP we just defined, since this switch also has layer 3 routing capabilities and will serve as the gateway for all three machines. Click on the multilayer switch, choose the Config tab in the window that appears, and then pick the FastEthernet interface that you want to configure.

**How do you enter simulation mode in Packet Tracer?**

> There was a button on the bottom right called simulation mode. To start it, click the play button

**How do you set which types of packets you want to see in Simulation Mode?**

> The IMCP packet, which can be setup using edit filters