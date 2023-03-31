# Lab 9-1 - More Static Routes

## Goals: 
Create the below network with the following criteria. 

1. Label all networks with NET ID

2. Label router ports with IP addresses.

3. Add static routes to all routers.

4. All PCS need correct IP addresses.

5. Test Machine need to be able to ping all PCS in each network.

6. Complete the below IP Table.

7 Upload completed lab with successful pings from Test Machine. 

## Notes in a GitHub: 

**A brief (one-sentence) summary describing what you did in the lab.**
>  We created a bunch of networks and connected them through Static Routing, then the devices were pinged to check the connection. 

**Any commands or instructions that you found useful and will need to use again in the future.**

> Make sure to include the gateways into the pcs!

> Routers use the lowest usable IP

> Step-by-Step Process: Follow the photo to create the set-up through packet tracer

> Router > Config > Static (Apply the router hops)

> Change clockwork to 64000
![image](https://user-images.githubusercontent.com/113251856/227562496-b88a554f-417d-45c5-82de-d49bcf80386f.png)


> Turn on Router ports manually!

> 
![image](https://user-images.githubusercontent.com/113251856/227561521-111f0e83-3088-4ce9-8d30-3bcff8cecf0d.png)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-f6469cd3-7fff-46b4-ea23-5525f5a9e412"><div dir="ltr" style="margin-left:-49.5pt;" align="left">

Name | Network Address | Subnet Mask | Lowest Useable IP | Highest Useable IP | Broadcast Address | IP for Default Router
-- | -- | -- | -- | -- | -- | --
Network 3 | 192.168.3.0 | 255.255.255.0 | 192.168.3.1 | 192.168.3.254 | 192.168.3.255 | 192.168.3.1
Network 2 | 192.168.2.0 | 255.255.255.0 | 192.168.2.1 | 192.168.2.254 | 192.168.2.255 | 192.168.2.1
Network 1 | 192.168.1.0 | 255.255.255.0 | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 | 192.168.1.1
Test/Net0 | 192.168.0.0 | 255.255.255.0 | 192.168.0.1 | 192.168.0.254 | 192.168.0.255 | 192.168.0.1
R1/R2 | 192.168.10.0 | 255.255.255.252 | 192.168.10.1 | 192.168.10.2 | 192.168.10.3 | Point-to-Point
R2/R3 | 192.168.10.4 | 255.255.255.252 | 192.168.10.5 | 192.168.10.6 | 192.168.10.7 | Point-to-Point

</div></b><!--EndFragment-->
</body>
</html>

> Manually add this to the Router to get more ports
![image](https://user-images.githubusercontent.com/113251856/227556891-2e64984f-6f5c-41c3-a560-eeb6f73f2702.png)
![image](https://user-images.githubusercontent.com/113251856/227561035-4774e8d4-6ce5-4633-b141-d1b0ac8ccf39.png)

> To try and avoid some errors with switch ports connection, try this
![image](https://user-images.githubusercontent.com/113251856/228701301-97d40d25-c61d-4fe2-bea0-cc8051b6dca7.png)
![image](https://user-images.githubusercontent.com/113251856/228911784-daad35a5-10e9-430c-b6b3-fc8701097922.png)


> [Savannah's Notes (Ch.7)](https://github.com/savannahc502/SavC-Champlain-Tech-Journal/wiki/NET-150_SP23)


**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.**

> Most of the problems have been applied above to try and solve them, but remember how to use Static Routing and apply Router hops. I had trouble trying to remember how the routing hops worked. 