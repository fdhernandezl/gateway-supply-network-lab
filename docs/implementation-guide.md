# Implementation and practice guide

I use this sequence to rebuild the network without mixing addressing problems with ACL problems. The configuration references contain the updated reference rule sets. These examples explain the main steps rather than repeating six full exports.

## 1. Place and cable the devices

Use Cisco 2911 routers, 2960-24TT switches, PC-PT clients, Server-PT servers, WRT300N guest APs, and wireless laptops. Follow [the port map](addressing-and-port-map.md). Connect each AP through Ethernet 1. Save a cabled checkpoint before configuring.

## 2. Set device identity and local credentials

Example on HQ-R1; use the matching hostname on every business device:

```text
enable
configure terminal
hostname HQ-R1
ip domain-name gateway.test
enable secret REPLACE_WITH_LAB_ENABLE_SECRET
username REPLACE_WITH_LAB_ADMIN_USER secret REPLACE_WITH_LAB_ADMIN_SECRET
banner motd #Gateway Supply Co. Authorized access only.#
```

Credentials control access. The banner states intended use but does not enforce it. Use new lab-only values rather than published placeholders.

## 3. Create VLANs and access ports

Create HQ VLANs 10,20,30,40,50,99,998,999 on both HQ switches. At the warehouse create 10,50,99,998,999. Example:

```text
vlan 20
 name FINANCE
exit
interface fa0/1
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
exit
```

This example is HQ-SW2's Finance port. Use the exact memberships in the port map. The AP ports are access VLAN50 but have no BPDU Guard. VLANs separate broadcast domains; routing and ACLs are still needed to control communication.

## 4. Configure trunks and unused ports

HQ trunk example:

```text
interface gi0/1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,99,999
exit
```

Use 10,50,99,999 on WH-SW1's trunk. HQ-SW1 uses both Gi0/1 and Gi0/2; HQ-SW2 uses Gi0/1. Native VLAN999 must match the router and switch ends.

Park and shut down HQ-SW1 Fa0/5-24, HQ-SW2 Fa0/4-24 plus Gi0/2, and WH-SW1 Fa0/5-24 plus Gi0/2. Example for HQ-SW1:

```text
interface range fa0/5 - 24
 switchport mode access
 switchport access vlan 998
 shutdown
exit
```

Do not include active trunks in this range. VLAN998 is excluded from trunks.

## 5. Configure spanning tree and endpoint port security

```text
! HQ-SW1
spanning-tree vlan 10,20,30,40,50,99,999 priority 24576
! HQ-SW2, in its own console
spanning-tree vlan 10,20,30,40,50,99,999 priority 28672
```

Lower priority makes HQ-SW1 the preferred root. This topology still has only one interswitch path.

On wired PC ports, use sticky learning and restrict mode:

```text
interface fa0/1
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
```

Use fresh learned addresses when rebuilding. The public references omit the original learned bindings so different clients can learn their own MAC addresses. AP ports need multiple downstream client MACs and are excluded.

## 6. Configure VLAN gateways and management addresses

Example on HQ-R1:

```text
interface g0/0
 no shutdown
exit
interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.224
 ip nat inside
exit
interface g0/0.999
 encapsulation dot1Q 999 native
 no ip address
exit
```

Create every gateway in the addressing table. WH-R1 does not perform PAT. Switch example for HQ-SW2:

```text
interface vlan 99
 ip address 10.10.99.3 255.255.255.240
 no shutdown
exit
ip default-gateway 10.10.99.1
```

An SVI needs its VLAN active on a forwarding port/trunk to come up.

## 7. Configure DHCP and fixed services

Finance pool example:

```text
ip dhcp excluded-address 10.10.20.1 10.10.20.9
ip dhcp pool HQ-FINANCE
 network 10.10.20.0 255.255.255.224
 default-router 10.10.20.1
 dns-server 10.10.40.10
 domain-name gateway.test
exit
```

Create the six client pools from the exports. Guest pools use 203.0.113.10 for DNS. The later cleanup adds the DHCP domain suffix gateway.test to all six pools. Tests use full DNS names to avoid relying on suffix-search behavior. There is no DHCP relay requirement because each site's router serves its local VLANs.

On each server, use Desktop > IP Configuration for its fixed address, mask, gateway, and DNS. HQ-DNS1 serves the inventory and external A records. EXT-SRV1 serves only the external record. HQ-APP1 and EXT-SRV1 serve different sample HTTP pages. Keep only the documented services enabled.

## 8. Configure the private WAN, OSPF, and external exit

HQ example:

```text
interface g0/1
 ip address 10.255.0.1 255.255.255.252
 ip nat inside
 no shutdown
exit
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface g0/1
 network 10.255.0.0 0.0.0.3 area 0
 default-information originate
exit
ip route 0.0.0.0 0.0.0.0 198.51.100.1
```

Add all six HQ VLAN network statements from HQ-R1.cfg. WH uses 10.255.0.2/30, router ID2.2.2.2, its three local VLAN statements, and no static default or default-originate statement. The ISP is not an OSPF neighbor. Configure its two addressed links using ISP-R1.cfg.

HQ G0/2 uses 198.51.100.2/30 and ip nat outside. PAT example:

```text
ip nat inside source list NAT-SOURCES interface g0/2 overload
```

Define NAT-SOURCES using the six client-subnet permits in the export. The HQ private WAN is NAT inside so warehouse external traffic can be translated. Internal warehouse-to-inventory traffic does not need NAT.

## 9. Configure guest wireless access

Use each WRT300N as a LAN bridge: LAN address 10.10.50.2 or 10.20.50.2 with the matching mask, DHCP server off, and a LAN-port connection to VLAN50. Set SSIDs Gateway-HQ-Guest and Gateway-WH-Guest. Configure matching wireless security and a new lab-only wireless key on the AP and laptop. Change the AP administrator password separately under Administration > Management. No wireless or administrator keys are included in this package.

The AP bridge previously sent a BPDU that triggered BPDU Guard. Keep Guard off HQ-SW2 Fa0/3 and WH-SW1 Fa0/4. Keep it on PC/server ports.

## 10. Enable restricted SSH

On each business device, after hostname/domain/local-user configuration:

```text
crypto key generate rsa
! Choose 2048 bits at the prompt.
ip ssh version 2
ip access-list standard IT-SSH
 permit 10.10.30.0 0.0.0.15
 deny any
exit
line vty 0 4
 access-class IT-SSH in
 login local
 transport input ssh
 exec-timeout 5 0
exit
```

On switches, repeat for lines5-15. Use transport input none on ISP VTY lines. Test IT login before adding management data ACLs. The saved private file contains keys; rebuilt devices need fresh keys.

## 11. Apply source-VLAN policies

First verify DNS, inventory HTTP, external HTTP, OSPF, and PAT without data ACL attachments. Then create each complete active ACL from the sanitized exports, and attach one at a time using [the policy map](security-policy.md). Example:

```text
interface g0/0.99
 ip access-group HQ-MGMT-POLICY in
exit
```

Check the exact list name. The earlier HQ-MDMT-POLICY typo left the intended HQ management list unattached. A successful ping from IT alone did not prove that management-originated traffic was restricted.

After each attachment, test both a permitted service and an explicitly denied flow. If needed, restore the previous attachment or detach the new ACL from the console. Do not delete and rebuild a live attached ACL without a recovery plan.

## 12. Verify and save

```text
end
show ip interface brief
show access-lists
show ip route
show ip ospf neighbor
show ip nat translations
copy running-config startup-config
```

On switches also check show vlan brief, show interfaces trunk, show spanning-tree vlan 20, and show port-security interface fa0/1. Some commands apply only to routers or switches.

Save the .pkt separately. Reopen a copy and rerun the final validation checklist. Start each fault exercise from its own copy of the healthy baseline. Never claim a test passed from a configuration line alone.
