# Security policy

I placed extended ACLs inbound on each source VLAN's router subinterface. This lets me control traffic as it enters the routed network. An allow rule must come before the final deny.

## Service matrix

| Source | Permitted routed traffic | Other traffic |
| --- | --- | --- |
| Sales, Finance, Operations | DHCP UDP68 to 67; own gateway ICMP echo; internal DNS UDP/TCP53; inventory TCP80; external server TCP80; ICMP echo replies to IT | Denied |
| IT | DHCP bootstrap; IP traffic sourced from 10.10.30.0/28 | Other source addresses denied |
| Both guest networks | DHCP; UDP/TCP53 and TCP80 to 203.0.113.10 | Denied, including gateway ping |
| HQ server VLAN | DNS replies from 10.10.40.10; established HTTP replies from 10.10.40.11; established TCP and ICMP echo replies to IT | Denied |
| Both management VLANs | Established TCP replies from source port22 to IT; ICMP echo replies to IT | Denied |
| Business-device VTY lines | SSH from 10.10.30.0/28 using a local account | Other sources and Telnet excluded |

## Attachment map (December 6 audit; retained in updated references)

| Router | Interface | ACL | Direction |
| --- | --- | --- | --- |
| HQ-R1 | G0/0.10 | HQ-SALES-POLICY | Inbound |
| HQ-R1 | G0/0.20 | HQ-FINANCE-POLICY | Inbound |
| HQ-R1 | G0/0.30 | HQ-IT-POLICY | Inbound |
| HQ-R1 | G0/0.40 | HQ-SERVERS-POLICY | Inbound |
| HQ-R1 | G0/0.50 | HQ-GUEST-POLICY | Inbound |
| HQ-R1 | G0/0.99 | HQ-MGMT-POLICY | Inbound |
| WH-R1 | G0/0.10 | WH-OPS-IN | Inbound |
| WH-R1 | G0/0.50 | WH-GUEST-POLICY | Inbound |
| WH-R1 | G0/0.99 | WH-MGMT-POLICY | Inbound |

`IT-SSH` protects VTY lines. `NAT-SOURCES` selects addresses for PAT and is not a traffic security policy. Guest private-address denies follow the DHCP exception and precede the external service permits.

## What the policy does not prove

`established` checks ACK/RST flags rather than keeping session state. DNS response rules also do not track requests. The DHCP exception is broad within its UDP ports. Trusting the IT subnet is not user authentication or complete anti-spoofing protection.

Traffic between devices in one VLAN bypasses these router ACLs. Guest peers and the AP management page remain in the guest LAN. The wireless extension therefore does not provide client isolation or a separate AP management network.

Port security uses sticky MAC learning and restrict mode on wired PC ports, including the guest PCs. BPDU Guard is applied to PC/server ports but excluded from the guest AP links after the AP bridge triggered it. No infrastructure trunk has PortFast, BPDU Guard, or sticky port security configured.

The updated, sanitized rules are in [configs](../configs/README.md). The four inactive rollback lists were removed from these references. The latest saved IOS commands were compared against the sanitized references and matched.

## Demonstration-only changes

The original secured lab is the basis for this policy. The demonstration binary retains all data ACLs and IT-SSH VTY access-class definitions, but VTY remote transport is disabled until locally provisioned. The guest WLANs use open authentication and AP HTTP administration is disabled. These changes avoid distributing credentials; they are not security recommendations for a real network.
