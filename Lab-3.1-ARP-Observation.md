Remember, for each lab your tech journal should include:

    A brief (one sentence) summary describing what you did in the lab.
    Any commands or instructions that you found useful and will need to use again in the future.
    Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
    Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this    document.
**Tech Journal**

In this lab found the gateways MAC address, we found the reply packets from the gateway, we found the message in the ARP request and reply, I pinged my neighbors system and analyzed the ARP packets from it and I pinged googles public DNS server and analyzed those packets. Some commands I used was `arp -d` which cleared the ARP cache and I used the `ping` command which shows if a specific address is online or not. I did not run into any problems during this lab. 


**Lab Question**

Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.

Here is how to dump your ARP cache in linux

1. Open terminal 
2. Type `sudo ip -s -s neigh flush all`

