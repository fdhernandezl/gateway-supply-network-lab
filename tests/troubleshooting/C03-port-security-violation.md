# C03 | Switch port-security violation

**Date:** December 11, 2026 | **Status:** Completed, original endpoint recovered (operator-reported)

## Fault and symptom

I replaced the authorized HQ-SALES1 client with an unexpected PC. The new PC could not obtain a DHCP lease and HQ-SW1 reported a port-security violation. When I reconnected HQ-SALES1, connectivity was restored.

## Diagnosis and root cause

The documented sales access port is HQ-SW1 Fa0/1, configured for sticky MAC learning, maximum one MAC and restrict mode. The unexpected source MAC violated the learned binding. Restrict mode is intended to drop violating traffic rather than disable the entire port. The actual violation count and port state output were not retained.

## Recovery and verification

I reconnected the original authorized endpoint and confirmed connectivity returned. I did not claim to clear or replace the sticky MAC binding. The recorded switch violation plus failed DHCP and successful recovery support the diagnosis.

## Repeatable checks

In a separate copy, inspect `show port-security interface fa0/1` and `show port-security address` on HQ-SW1 before and after substituting a client. Restore the original endpoint and verify its connectivity. Do not use production ports or clear learned bindings just to make a test pass.

## Lesson learned

A DHCP failure can originate at Layer 2. The switch violation was a better clue than assuming the DHCP pool was misconfigured.
