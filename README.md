# Gateway Supply: Two-Site Network Design and Security Lab

**Frank Hernandez | Networking portfolio | Project 1 of 3**

I built this lab in Cisco Packet Tracer to practice designing, securing, and troubleshooting a small business network. Gateway Supply Co. is a fictional construction-material distributor with 38 employees across a headquarters in St. Louis and a regional warehouse. My goal was to give employees access to the services they need while keeping guest access and network administration separate.

![Logical topology of the headquarters, warehouse and simulated ISP](diagrams/topology.png)

*Logical diagram based on the audited implementation, not a Packet Tracer screenshot.*

## Project outcome

I implemented the network, tested selected permitted and denied flows, saved the configuration, and repeated selected tests after reopening the Packet Tracer file. I also introduced and resolved four controlled faults: a DNS service outage, an intersite link failure, a switch port-security violation, and a missing DHCP DNS setting.

The documentation includes the earlier saved-state audit and my subsequent configuration cleanup. I compared the updated configuration references with the final `.pkt`: all six sanitized IOS command sets match, all running/startup configurations match, and the DHCP and ACL cleanup is saved. The original working simulation is not distributed. A separate credential-stripped [demonstration file](packet-tracer/gateway-supply-demo.pkt) is included in this release candidate; it has passed static inspection but must be opened and tested before publication. SSH and AP administration are disabled and guest Wi-Fi is open in the demonstration copy only. The complete original acceptance matrix and six planned fault exercises are not claimed as completed.

## Technologies and skills

- VLAN segmentation, VLSM subnetting, 802.1Q trunks, router-on-a-stick and management SVIs.
- Single-area OSPF, static/default routing and centralized NAT/PAT for a simulated external network.
- Local DHCP, internal DNS and sample inventory HTTP services.
- Extended ACLs on source VLANs, SSH restricted to the IT subnet, local authentication and banners.
- Sticky port security in restrict mode, BPDU Guard, STP priorities and unused-port shutdown.
- Guest wireless access at both sites, structured fault isolation and recovery testing.

## Selected validation results

| Scenario | Observed result |
| --- | --- |
| Warehouse inventory and external access after reopening | Both pages loaded from WH-OPS1 |
| HQ wireless guest after reopening | External site loaded; direct internal inventory access blocked |
| IT administration | IT SSH worked; Sales SSH was blocked during implementation |
| DNS service outage | Name failed; inventory IP worked; restored DNS recovered the hostname |
| Intersite link failure | Inventory hostname failed; restored link recovered access and OSPF FULL |
| Port-security violation | Unexpected PC failed DHCP; switch reported a violation; original PC recovered |
| Missing DHCP DNS setting | Valid IP lease without DNS; hostname failed but inventory IP worked; renewal after correction recovered access |

These are operator-reported results from my original secured lab sessions, not results from the sanitized demo. See [test records](tests/README.md) for scope, dates and evidence limitations.

## Explore the repository

| Resource | Purpose |
| --- | --- |
| [Packet Tracer demo and validation steps](packet-tracer/README.md) | Demonstration file, security differences and local setup |
| [Business case](docs/business-case.md) | Scenario, objectives and scope |
| [Addressing and port map](docs/addressing-and-port-map.md) | VLANs, IP assignments and cabling |
| [Security policy](docs/security-policy.md) | Permitted services and ACL attachments |
| [Implementation guide](docs/implementation-guide.md) | Configuration order, examples and tradeoffs |
| [Configuration references](configs/README.md) | Six sanitized IOS references |
| [Audit findings](docs/audit-findings.md) | Historical audit, final saved-state checks and limitations |
| [Functional validation](tests/README.md) | Recorded results and remaining checks |
| [Troubleshooting](tests/troubleshooting/README.md) | Four completed fault reports and six separate planned exercises |
| [Design limitations](docs/design-decisions-and-limitations.md) | Decisions, constraints and future improvements |

## Opening the demonstration

Use Cisco Packet Tracer 9.0.0.0810 or a compatible version. Open a disposable copy of `packet-tracer/gateway-supply-demo.pkt`. Follow the [demo validation checklist](packet-tracer/README.md) before publication; container integrity has been checked, but GUI loading and network operation have not yet been confirmed. To practice authenticated SSH or wireless security, configure fresh credentials on a separate local-only copy.

## Rebuilding the lab

The final source was verified as Packet Tracer 9.0.0.0810 with three Cisco 2911 routers and three 2960-24TT switches. Start with the port map and implementation guide. Create the VLAN databases, configure server/AP GUI settings, substitute new local credentials and generate fresh RSA keys. Allow sticky MAC addresses to be learned from your own endpoints. The configuration files are references, not unattended deployment scripts.

## What I learned

The biggest lesson was that connectivity alone is not enough to validate a network. For example, when a hostname failed, testing the inventory server directly by IP helped me separate DNS problems from routing or application problems. During the ACL implementation, I also learned that a correctly defined policy is useless if the wrong name is attached to an interface. I practiced checking the actual failure, correcting the root cause, and retesting instead of making several changes at once.

## Limitations and next steps

This is a learning lab, not a production deployment. It has no encrypted WAN, redundant paths, stateful firewall, guest peer isolation or real inventory application. The next portfolio projects will use the same fictional company to explore identity services and security monitoring in separate lab environments.
