# C02 | HQ-to-warehouse link failure

**Date:** December 11, 2026 | **Status:** Completed, recovered (operator-reported)

## Fault and symptom

I interrupted the HQ-to-warehouse link. The warehouse inventory hostname returned a resolution error while the link was down. When the link was restored, the inventory page loaded again. I also confirmed that the OSPF neighbor returned to FULL after recovery.

## Diagnosis and root cause

The warehouse depends on the single private WAN path for HQ DNS and the inventory service. The documented transit is HQ-R1 G0/1 to WH-R1 G0/1 (`10.255.0.0/30`). The induced link outage interrupted this dependency. I did not change the OSPF area for this exercise.

## Recovery and verification

I restored the link, checked the OSPF neighbor and retested inventory access. Both OSPF FULL and successful inventory access were reported. The exact side of link interruption, timestamps, route table during the outage, local DHCP and external access during failure were not retained, so I do not claim those separate test results.

## Repeatable checks

In a disposable copy, use `show ip interface brief`, `show ip ospf neighbor` and `show ip route` on the business routers to isolate link and route loss. Restore the interface/link, wait for adjacency and route convergence, and retry the same URL. These are diagnostic references, not a captured transcript.

## Lesson learned

OSPF can recover routing after a link returns, but a single physical path provides no failover. A failed hostname can also be caused by a remote DNS path being unavailable.
