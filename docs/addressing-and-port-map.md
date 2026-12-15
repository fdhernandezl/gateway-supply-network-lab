# Addressing and port map

This map is based on the December 6 saved-state audit. All 17 wired connections and cable types match the December 14 final saved file. I used separate subnets for each department and site. VLAN numbers identify local roles; VLAN10 at HQ is not the same broadcast domain as VLAN10 at the warehouse. Gateways use .1, and .2-.9 are reserved in each client subnet.

| Site | VLAN | Purpose | Network | Mask | Gateway | Broadcast | DHCP last octets |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HQ | 10 | Sales | 10.10.10.0/27 | 255.255.255.224 | 10.10.10.1 | 10.10.10.31 | .10-.30 |
| HQ | 20 | Finance | 10.10.20.0/27 | 255.255.255.224 | 10.10.20.1 | 10.10.20.31 | .10-.30 |
| HQ | 30 | IT | 10.10.30.0/28 | 255.255.255.240 | 10.10.30.1 | 10.10.30.15 | .10-.14 |
| HQ | 40 | Servers | 10.10.40.0/28 | 255.255.255.240 | 10.10.40.1 | 10.10.40.15 | Static |
| HQ | 50 | Guests | 10.10.50.0/26 | 255.255.255.192 | 10.10.50.1 | 10.10.50.63 | .10-.62 |
| HQ | 99 | Management | 10.10.99.0/28 | 255.255.255.240 | 10.10.99.1 | 10.10.99.15 | Static |
| WH | 10 | Operations | 10.20.10.0/26 | 255.255.255.192 | 10.20.10.1 | 10.20.10.63 | .10-.62 |
| WH | 50 | Guests | 10.20.50.0/27 | 255.255.255.224 | 10.20.50.1 | 10.20.50.31 | .10-.30 |
| WH | 99 | Management | 10.20.99.0/28 | 255.255.255.240 | 10.20.99.1 | 10.20.99.15 | Static |

## Fixed infrastructure addresses

| Device | Address | Gateway |
| --- | --- | --- |
| HQ-DNS1 | 10.10.40.10/28 | 10.10.40.1 |
| HQ-APP1 | 10.10.40.11/28 | 10.10.40.1 |
| EXT-SRV1 | 203.0.113.10/24 | 203.0.113.1 |
| HQ-SW1 VLAN99 | 10.10.99.2/28 | 10.10.99.1 |
| HQ-SW2 VLAN99 | 10.10.99.3/28 | 10.10.99.1 |
| WH-SW1 VLAN99 | 10.20.99.2/28 | 10.20.99.1 |
| HQ-R1 G0/1 | 10.255.0.1/30 | Private transit |
| WH-R1 G0/1 | 10.255.0.2/30 | Private transit |
| HQ-R1 G0/2 | 198.51.100.2/30 | 198.51.100.1 |
| ISP-R1 G0/0 | 198.51.100.1/30 | Transit |
| ISP-R1 G0/1 | 203.0.113.1/24 | External LAN |
| HQ guest AP LAN | 10.10.50.2/26 | Local bridge |
| WH guest AP LAN | 10.20.50.2/27 | Local bridge |

VLAN999 is native and has no routed IP service. VLAN998 contains unused, administratively shut ports and is excluded from trunks. HQ trunks allow 10,20,30,40,50,99,999; the warehouse trunk allows 10,50,99,999.

## Wired connections recorded in the December 6 audit

| Device A | Port A | Device B | Port B | Cable type |
| --- | --- | --- | --- | --- |
| HQ-R1 | GigabitEthernet0/1 | WH-R1 | GigabitEthernet0/1 | eCrossOver |
| HQ-R1 | GigabitEthernet0/2 | ISP-R1 | GigabitEthernet0/0 | eCrossOver |
| ISP-R1 | GigabitEthernet0/1 | EXT-SRV1 | FastEthernet0 | eCrossOver |
| HQ-R1 | GigabitEthernet0/0 | HQ-SW1 | GigabitEthernet0/1 | eStraightThrough |
| HQ-SW1 | GigabitEthernet0/2 | HQ-SW2 | GigabitEthernet0/1 | eCrossOver |
| WH-R1 | GigabitEthernet0/0 | WH-SW1 | GigabitEthernet0/1 | eStraightThrough |
| HQ-SW1 | FastEthernet0/1 | HQ-SALES1 | FastEthernet0 | eStraightThrough |
| HQ-SW1 | FastEthernet0/2 | HQ-IT1 | FastEthernet0 | eStraightThrough |
| HQ-SW1 | FastEthernet0/3 | HQ-DNS1 | FastEthernet0 | eStraightThrough |
| HQ-SW1 | FastEthernet0/4 | HQ-APP1 | FastEthernet0 | eStraightThrough |
| HQ-SW2 | FastEthernet0/1 | HQ-FIN1 | FastEthernet0 | eStraightThrough |
| HQ-SW2 | FastEthernet0/2 | HQ-GUEST1 | FastEthernet0 | eStraightThrough |
| HQ-SW2 | FastEthernet0/3 | HQ-GUEST-AP1 | Ethernet 1 | eStraightThrough |
| WH-SW1 | FastEthernet0/1 | WH-OPS1 | FastEthernet0 | eStraightThrough |
| WH-SW1 | FastEthernet0/2 | WH-OPS2 | FastEthernet0 | eStraightThrough |
| WH-SW1 | FastEthernet0/3 | WH-GUEST1 | FastEthernet0 | eStraightThrough |
| WH-SW1 | FastEthernet0/4 | WH-GUEST-AP1 | Ethernet 1 | eStraightThrough |

The APs use LAN Ethernet 1, not their Internet ports. Wireless laptop associations are represented separately in the diagram. Client IPs are assigned by DHCP, so I record their current addresses when testing instead of assuming .10 will always identify the same client.
