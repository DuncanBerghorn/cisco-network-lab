# Cisco routing and access control in Packet Tracer

Cisco Packet Tracer · [Portfolio](https://duncan.coastalritechhelp.com/#cisco-network) · [Duncan Berghorn](https://www.linkedin.com/in/duncanberghorn/)

All six internal PCs reached the home office. The outside ping timed out. How could I tell whether the access rule worked?

## Setup

I configured VLANs, trunks and EtherChannel for local traffic, then used OSPF and a GRE tunnel to connect sites. I checked return traffic before testing the outside path.

## What I checked

I recorded the deny counter on the Merida router, sent one more outside ping and checked the same rule again. The count rose from 1 to 2.

![Packet Tracer lab with six internal hosts and the home office PC](topology.png)

## What I learned

A timeout can also mean a missing route. The counter gave me an independent check for this specific test.

This was a learning lab with AI assistance during setup and testing. The results describe my own lab. Device and account details have been omitted where appropriate.

[Review the checks](verification.md)
