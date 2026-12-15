# Controlled troubleshooting exercises

I completed four controlled exercises on December 11, 2026. The reports below document observed symptoms, the root cause, recovery and what I learned. Exact console output is not retained; results are operator-reported. The command suggestions are repeatable diagnostic references, not claims that each command was executed.

| ID | Exercise | Reported result |
| --- | --- | --- |
| [C01](C01-dns-service-outage.md) | Internal DNS service outage | Recovered |
| [C02](C02-intersite-link-failure.md) | HQ-to-warehouse WAN link failure | Recovered; OSPF FULL |
| [C03](C03-port-security-violation.md) | Unexpected device on an employee access port | Blocked; original PC recovered |
| [C04](C04-missing-dhcp-dns.md) | Missing DNS option in Operations DHCP pool | Recovered after restoring DNS and renewing lease |

## Original planned exercises (not confirmed complete)

| Plan ID | Specific fault | Status |
| --- | --- | --- |
| [F01](planned/F01.md) | Wrong access VLAN | Not verified |
| [F02](planned/F02.md) | Missing Finance VLAN on trunk | Not verified |
| [F03](planned/F03.md) | Wrong DHCP default gateway | Not verified |
| [F04](planned/F04.md) | OSPF area mismatch | Not verified |
| [F05](planned/F05.md) | ACL rule order | Not verified |
| [F06](planned/F06.md) | Missing PAT source subnet | Not verified |

A missing DNS setting is not the same as a wrong gateway. A physical/link outage is not an OSPF area mismatch. I did not count the four completed alternatives as completed F01-F06 exercises. Keep the original plan worksheets for future practice.
