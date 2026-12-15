# Cisco Packet Tracer · Verifying an access rule

Six internal PCs could reach the home office. An outside ping timed out. I wanted to know whether the router had blocked that packet or whether the route was broken.

![Packet Tracer topology with the six internal hosts and the home office](topology.png)

## How I narrowed it down

I used VLANs, trunks and EtherChannel on the local network, with OSPF and a GRE tunnel between sites. I checked the return path before looking at the access rule on the Merida router.

| Observation | What I could conclude |
| --- | --- |
| All six internal hosts reached the home office | The tested internal paths worked. |
| The outside ping timed out | There was no reply. Routing and filtering were both possible explanations. |
| The same deny counter went from 1 to 2 after one more ping | The rule matched another packet during the test. That supported filtering as the explanation. |

On a busy router, other traffic could increment the same counter. I’d repeat the test in a controlled window and match the source, destination and protocol before attributing a change to one packet.

[Lab verification notes](verification.md) · [Portfolio case study](https://duncan.coastalritechhelp.com/#cisco-network)
