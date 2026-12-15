# C01 | DNS service outage

**Date:** December 11, 2026 | **Status:** Completed, recovered (operator-reported)

## Fault and symptom

I turned off the internal DNS service. Accessing `http://inventory.gateway.test` returned a hostname resolution error. Accessing `http://10.10.40.11` directly still loaded the inventory page.

## Diagnosis and root cause

The direct-IP test was useful because it separated name resolution from basic routing and HTTP reachability. The inventory service was still reachable; the internal DNS service on HQ-DNS1 (`10.10.40.10`) had been disabled. This was different from an earlier implementation issue where an incorrect DNS A record caused a similar symptom.

## Recovery and verification

I restored DNS and confirmed the inventory page loaded again by hostname. The direct-IP success during the outage and hostname recovery after restoration are the recorded observations.

## Repeatable checks

In a disposable lab copy, inspect HQ-DNS1 > Services > DNS; compare the browser using the FQDN and direct IP; check the client's DNS address and A record if needed. Restore the service and repeat the same browser test. The exact client name and console output were not retained.

## Lesson learned

A hostname failure does not automatically mean the web server or network is down. Testing the same service by IP gives me a useful starting point.
