# Configuration audit findings

Author: Frank Hernandez  
Review date: December 6, 2026  
Source: gateway-supply-current(2).pkt  
Packet Tracer version: 9.0.0.0810  
Source SHA-256: `2b635c684e13571399a941099b9fa86a1318368d0c07e8d06614691a2a53f45e`

## Result

I compared the saved configuration with the November 12 systems plan and the implementation changes recorded during this lab. The earlier HQ management ACL attachment typo is corrected: G0/0.99 now references HQ-MGMT-POLICY. All nine routed business VLANs reference defined inbound policies. Running and startup configurations match on all six routers and switches.

I did not identify another blocking configuration mismatch in this static review. This is not a live simulation test or a statement that the full project acceptance criteria are complete.

## Checks and limits

62 of 62 recorded static checks passed. The count describes the checks in this package, not the original 22 acceptance tests. It is not a security score.

| Check | Result | Saved evidence |
| --- | --- | --- |
| HQ-R1 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| HQ-R1 ACL references | PASS | All interface and VTY references resolve to defined lists |
| HQ-R1 SSH control | PASS | SSHv2, 2048-bit RSA metadata, IT-SSH and local login on all saved VTY blocks |
| HQ-R1 VLAN 10 policy | PASS | HQ-SALES-POLICY attached inbound |
| HQ-SALES-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-R1 VLAN 20 policy | PASS | HQ-FINANCE-POLICY attached inbound |
| HQ-FINANCE-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-R1 VLAN 30 policy | PASS | HQ-IT-POLICY attached inbound |
| HQ-IT-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-R1 VLAN 40 policy | PASS | HQ-SERVERS-POLICY attached inbound |
| HQ-SERVERS-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-R1 VLAN 50 policy | PASS | HQ-GUEST-POLICY attached inbound |
| HQ-GUEST-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-R1 VLAN 99 policy | PASS | HQ-MGMT-POLICY attached inbound |
| HQ-MGMT-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| WH-R1 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| WH-R1 ACL references | PASS | All interface and VTY references resolve to defined lists |
| WH-R1 SSH control | PASS | SSHv2, 2048-bit RSA metadata, IT-SSH and local login on all saved VTY blocks |
| WH-R1 VLAN 10 policy | PASS | WH-OPS-IN attached inbound |
| WH-OPS-IN default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| WH-R1 VLAN 50 policy | PASS | WH-GUEST-POLICY attached inbound |
| WH-GUEST-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| WH-R1 VLAN 99 policy | PASS | WH-MGMT-POLICY attached inbound |
| WH-MGMT-POLICY default deny | PASS | Explicit final deny; rule text reviewed against service matrix |
| HQ-SW1 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| HQ-SW1 ACL references | PASS | All interface and VTY references resolve to defined lists |
| HQ-SW1 SSH control | PASS | SSHv2, 2048-bit RSA metadata, IT-SSH and local login on all saved VTY blocks |
| HQ-SW2 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| HQ-SW2 ACL references | PASS | All interface and VTY references resolve to defined lists |
| HQ-SW2 SSH control | PASS | SSHv2, 2048-bit RSA metadata, IT-SSH and local login on all saved VTY blocks |
| WH-SW1 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| WH-SW1 ACL references | PASS | All interface and VTY references resolve to defined lists |
| WH-SW1 SSH control | PASS | SSHv2, 2048-bit RSA metadata, IT-SSH and local login on all saved VTY blocks |
| ISP-R1 persistence | PASS | RUNNINGCONFIG equals STARTUPCONFIG line for line |
| ISP-R1 ACL references | PASS | All interface and VTY references resolve to defined lists |
| HQ VLAN 10 address | PASS | 10.10.10.1 255.255.255.224 |
| HQ VLAN 20 address | PASS | 10.10.20.1 255.255.255.224 |
| HQ VLAN 30 address | PASS | 10.10.30.1 255.255.255.240 |
| HQ VLAN 40 address | PASS | 10.10.40.1 255.255.255.240 |
| HQ VLAN 50 address | PASS | 10.10.50.1 255.255.255.192 |
| HQ VLAN 99 address | PASS | 10.10.99.1 255.255.255.240 |
| WH VLAN 10 address | PASS | 10.20.10.1 255.255.255.192 |
| WH VLAN 50 address | PASS | 10.20.50.1 255.255.255.224 |
| WH VLAN 99 address | PASS | 10.20.99.1 255.255.255.240 |
| HQ-SW1 parked ports | PASS | All planned unused ports are shut down in VLAN998 |
| HQ-SW2 parked ports | PASS | All planned unused ports are shut down in VLAN998 |
| WH-SW1 parked ports | PASS | All planned unused ports are shut down in VLAN998 |
| HQ-SW1 endpoint BPDU Guard | PASS | PC/server ports guarded; AP uplinks reviewed separately |
| HQ-SW2 endpoint BPDU Guard | PASS | PC/server ports guarded; AP uplinks reviewed separately |
| WH-SW1 endpoint BPDU Guard | PASS | PC/server ports guarded; AP uplinks reviewed separately |
| HQ-SW1 STP priority | PASS | 24576 |
| HQ-SW2 STP priority | PASS | 28672 |
| ISP console-only VTY | PASS | Saved ISP VTY block disables incoming transport |
| HQ PAT source scope | PASS | Exactly the six client subnets |
| HQ PAT directions | PASS | PAT overload and HQ static default present; interface directions manually reviewed |
| HQ-R1 OSPF | PASS | Area0 on private transit only; local subnet statements manually reviewed |
| WH-R1 OSPF | PASS | Area0 on private transit only; local subnet statements manually reviewed |
| HQ-DNS1 server roles | PASS | Enabled server blocks: DNS_SERVER |
| HQ-APP1 server roles | PASS | Enabled server blocks: HTTP_SERVER |
| EXT-SRV1 server roles | PASS | Enabled server blocks: DNS_SERVER, HTTP_SERVER |
| HQ-GUEST-AP1 AP settings | PASS | AP DHCP off; administrator password nonempty and no longer default; values omitted |
| WH-GUEST-AP1 AP settings | PASS | AP DHCP off; administrator password nonempty and no longer default; values omitted |

The saved link endpoints also match the documented 17 wired connections. Server fixed addresses, DNS A records, management SVIs, trunk VLAN lists, policy rule order, and PAT interface directions were inspected. The wired-only 15-link baseline was expanded by two guest AP LAN links and two wireless clients.

## Findings to document or clean up

| ID | Classification | Finding | Action |
| --- | --- | --- | --- |
| A01 | Resolved | HQ-R1 used HQ-MDMT-POLICY instead of the defined HQ-MGMT-POLICY | Correct name now attached and saved; retain a negative test as evidence |
| A02 | Low, configuration hygiene | Four old rollback ACL definitions remain unattached | Optional removal after final validation; current active policies are correct |
| A03 | Minor plan deviation | All six DHCP pools omit the planned domain suffix | Document use of full hostnames, or add domain-name gateway.test if exact plan alignment is required |
| A04 | Documented change | Five-minute rather than ten-minute VTY idle timeout; guest PCs also have sticky port security | Record these choices |
| A05 | Scope extension | Two guest APs and two wireless clients added | Update topology, port map, and wireless limitations |
| A06 | Validation gap | No complete final acceptance workbook or six completed fault reports supplied for this audit | Execute and record final validation; do not infer results from this review |
| A07 | Publication handling | Private .pkt embeds credentials and key material | Keep original private; publish sanitized config references and a separately reviewed demo later |

The spelling of a remark or VLAN label is cosmetic when its identifier and forwarding configuration are correct. NTP is not configured in the current release, so I do not list it as a completed feature.

## Static versus runtime evidence

The conversation includes screenshots of service access, blocked traffic, and counters, plus reports that later policy tests passed. These support incremental progress. They do not establish that the entire final baseline passed the planned outage, persistence, DHCP, and controlled-fault procedures after every change.

The checklist in this package is a new final-review worksheet, not a recovered copy of acceptance_tests.csv. Its results remain Not run for this final baseline. The original plan calls for 22 acceptance tests and six fault reports; its separate acceptance CSV was not available to this audit.

No changes were made to the supplied .pkt. The configuration exports replace credentials and omit serial/license identifiers; network rules and attachments are retained.
