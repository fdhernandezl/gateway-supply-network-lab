# C04 | Missing DNS setting in a DHCP pool

**Date:** December 11, 2026 | **Status:** Completed, recovered (operator-reported)

## Fault and symptom

I removed the DNS server setting from the warehouse Operations DHCP pool and renewed WH-OPS1's lease. The client received a new valid IP from the pool but no DNS server address. `http://inventory.gateway.test` returned a hostname resolution error, while `http://10.10.40.11` still loaded the inventory page.

## Diagnosis and root cause

DHCP address allocation and basic IP connectivity were functioning. The missing `dns-server` option in `WH-OPERATIONS` prevented the client from learning the internal resolver address. This was a DHCP configuration fault, not a DNS service outage or a wrong default gateway.

## Recovery and verification

I restored the DHCP DNS setting and renewed the lease again, which restored normal operation. The intended resolver is HQ-DNS1 (`10.10.40.10`). The precise leased IP and raw `ipconfig` output were not retained.

## Repeatable checks

Check the client lease and the router pool. The intended correction is:

```text
configure terminal
ip dhcp pool WH-OPERATIONS
 dns-server 10.10.40.10
exit
end
```

Renew the lease on WH-OPS1 and compare the DNS address, direct-IP and hostname tests. These commands document the known-good setting rather than a captured console transcript.

## Lesson learned

A valid IP address is not proof that DHCP provided every required option. Checking the client's DNS and gateway separately helps narrow down the failure.
