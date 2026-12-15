# Design decisions and limitations

I chose a small topology so I could understand each traffic path instead of adding devices just to make the diagram look larger.

| Decision | Reason | Tradeoff |
| --- | --- | --- |
| Router-on-a-stick | Practice VLAN tagging and inter-VLAN routing with the available models | Shared router uplink and router dependency |
| OSPF area0 | Learn route exchange and centralized default advertisement | One WAN link; no alternate path |
| HQ PAT | Let both sites use one simulated external exit | Warehouse external access depends on HQ |
| Local DHCP | Keep address assignment simple at each site | Internal DNS/application still depend on HQ |
| Static DNS records | Make service tests repeatable | Records must be maintained manually |
| Service-specific ACLs | Show allowed and denied flows clearly | Rule order and return traffic require care |
| HTTP sample application | Demonstrate reachability without application development | No encryption, authentication, or real inventory management |
| SSH with IT source restriction | Limit remote CLI access | IT source addresses are trusted, not strong device identities |
| Sticky MAC and restrict mode | Practice endpoint port control without shutting ports for violations | Replacing a client can require clearing its learned MAC |
| Native999 and parking998 | Keep unused access ports separate from the native VLAN | Adds configuration to maintain |

## Differences from the November 12 systems plan

- I added two guest APs and two wireless laptops. The baseline originally used wired guest PCs only. The topology and port map here include this extension.
- VTY idle timeouts are five minutes rather than ten. This is a stricter idle-session setting.
- The earlier audited DHCP pools omitted the planned suffix. I later added gateway.test to all six pools according to the recorded cleanup. The updated references reflect that change. The full names inventory.gateway.test and www.external.test remain the test targets.
- Wired guest PCs also use sticky port security. Server ports do not.
- The PAT selection list is named NAT-SOURCES rather than NAT_CLIENTS. Its six selected networks match the design.
- Four inactive rollback ACLs were removed after the earlier audit, according to the cleanup record. Active policy names and attachments were retained.
- The server TCP DNS response permit includes established, which is more restrictive than an unrestricted source-port53 TCP permit.
- Minor description/name spelling differences have no forwarding effect.

These are recorded implementation differences. I have not changed the uploaded network to force an exact text match with the original plan.

## Accepted limits

I am not claiming a production deployment, redundant network, real internet access, or stateful perimeter firewall. A reachable next hop can leave the default route installed when the external service network fails. OSPF on the private transit is not authenticated. There is no intersite encryption, guest client isolation, DHCP snooping, dynamic ARP inspection, 802.1X, or monitoring platform.

The December 14 saved configuration confirms no NTP client setup and disabled NTP services on the three servers. Clock/NTP work mentioned during earlier practice is not presented as an implemented feature of this release.

## Demonstration distribution

The downloadable demonstration is a modified copy, not the original secured lab. SSH, AP web administration and authenticated wireless are intentionally unavailable until configured locally. Guest WLANs are open for isolated simulation only. Simulated MAC bindings are retained to avoid changing port-security behavior. Built-in public trust certificates and simulated device identifiers are not authentication secrets. The demonstration passed static inspection and selected local Packet Tracer runtime tests. These results do not represent exhaustive validation or production security certification.
