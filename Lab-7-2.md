# Lab 7-2 - VLSM - Deliverables 2 & 3

## Goals: 

Background:
> PPC uses the private class B space of 172.16.0.0/16.  Currently all hosts are on the same network which is causing hate and discontent due to network performance impacts (hence, the sacking of Henry).  Here is some information which may help you in designing your subnet scheme.

Mumbai Divisions:
> Manufacturing will need 612 hosts

> Engineering will need 31 hosts

North American Divisions:
> Sales is the largest division with a host requirement of 1200

> HR needs 10 hosts  (Originally was 15, changed to match video!)

> Accounting will need space for 24 hosts (note gateways are part of this number too)

## Notes in a GitHub: 

**A brief (one-sentence) summary describing what you did in the lab.**
>  

**Any commands or instructions that you found useful and will need to use again in the future.**
> [Google Sheets](https://docs.google.com/spreadsheets/d/1346eTLvbMpXSdHGDP-UwFZgMjouKZdCDdQYO3wxZyGs/edit#gid=0)

> [Subnetting Explained](https://champlain.instructure.com/courses/2027978/pages/subnetting-explained?module_item_id=94869287) 

> [Example of Google Sheets](https://drive.google.com/file/d/1OQB-hNl4Rd5i_nGaxCwFAGJGfFr3bMmV/view ) 

> [Savannah's Notes (Ch.7)](https://github.com/savannahc502/SavC-Champlain-Tech-Journal/wiki/NET-150_SP23)

> Variable Length Subnet Mask (VLSM): a subnet -- a segmented piece of a larger network -- design strategy where all subnet masks can have varying sizes. This process of "subnetting subnets" enables network engineers to use multiple masks for different subnets of a single class A, B or C network.

**Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.**

> There was a problem having the devices ping each other despite having everything correct. There is an email from Ginter on some of the possible solutions [Here](https://mail.google.com/mail/u/0/?tab=rm&ogbl#inbox/FMfcgzGrcrnmqJDMdcDNGzCpNBfmvnGd)

> Make sure to carefully check there are no errors. There was a tiny error with the IP addresses that was throwing off the deliverables and making pings fail. 