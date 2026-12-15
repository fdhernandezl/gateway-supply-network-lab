# Business case and scope

I built this project around Gateway Supply Co., a fictional construction-material distributor. Its headquarters in St. Louis has Sales, Finance, and IT staff, while a regional warehouse needs access to the inventory page hosted at HQ.

The scenario starts with a flat network that mixes employee and visitor devices. My goal was to separate those roles, provide reliable addressing, connect the two sites, and allow only the services each group needs.

The company scenario has 38 employees: 10 in Sales, 6 in Finance, 2 in IT, and 20 in warehouse Operations. I used representative endpoints rather than creating a device for every employee. These are scenario numbers, not a capacity or performance measurement.

## What I implemented

- Local VLANs and VLSM subnets with router-on-a-stick gateways.
- Single-area OSPF across a private Ethernet WAN.
- Local DHCP at each site and fixed DNS records for the inventory and external pages.
- Shared external access through HQ using PAT.
- Source-VLAN ACLs, IT-only SSH management, switch port protections, and unused-port shutdown.
- A wired guest PC and a guest wireless AP/laptop at each site.

## Boundaries

The WAN is a simulated private connection, not an encrypted VPN. The external website is also simulated. The inventory page has sample data and no application login or database. High availability, production throughput, stateful firewalling, and compliance certification are outside this project.

My deliverable is a documented learning lab that another student can inspect and rebuild. Final acceptance and controlled-fault evidence are separate from the static configuration audit.
