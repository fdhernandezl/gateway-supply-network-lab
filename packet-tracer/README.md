# Packet Tracer demonstration

## Files and scope

- `gateway-supply-demo.pkt`: credential-stripped demonstration file, Packet Tracer 9.0.0.0810.
- SHA-256: `9d177539a9ecbccf9f4abc8b2c449bef3da2c618cf2c23f0fed28f8e23bc2543`.
- [Static sanitization report](../docs/demo-sanitization-checks.json): 23 grouped checks passed.

The original working file remains private and unchanged. The demonstration file was successfully re-encoded, authenticated, decompressed and parsed. I also opened a disposable copy in Packet Tracer and performed selected runtime validation. These checks support the functionality of the demonstration but do not constitute exhaustive testing or a guarantee about all undocumented container fields.

## Intentional differences from the secured lab

- Local IOS administrator and enable secrets removed from running, startup and saved switch flash configurations. Generated RSA key material cleared. Remote VTY transport disabled; the IT-only access-class remains in place.
- AP web administration credentials cleared and its HTTP administration service disabled. Guest AP and laptop wireless authentication changed to open mode with saved shared keys removed. Use this configuration only in the isolated simulator.
- Inactive FTP accounts, stored cellular credentials, multiuser password and command history removed; recent-file paths and selected profile metadata cleared.
- VLANs, trunks, IP addressing, DHCP, DNS, OSPF, NAT/PAT, data ACLs, port-security configuration, simulated MAC bindings and wired topology retained. These statements describe saved records, not proven runtime behavior.

## Runtime validation and reproduction procedure

1. Keep the exact downloaded demo unchanged. Make a disposable local copy for testing. Open it in Packet Tracer 9.0.0.0810 and confirm the workspace loads without warnings or missing devices. Wait for spanning-tree and OSPF convergence.
2. On the router consoles, confirm `show ip ospf neighbor` reports FULL and `show ip route` contains the remote networks. Check all required interfaces and trunks.
3. On WH-OPS1, renew DHCP and confirm the correct lease, gateway and DNS; open `http://inventory.gateway.test` and `http://www.external.test`.
4. On a guest laptop at each site, confirm association to the intended simulated SSID, DHCP lease and external HTTP access; verify internal inventory access is blocked. If association fails, record the symptom rather than claiming a pass. Do not publish an unreviewed local fix.
5. Verify port security and permitted/denied application traffic using the original [validation worksheet](../tests/final-validation-checklist.csv). Confirm VTY remote access is unavailable by design in the demo; do not treat an SSH failure as proof that the IT-only access-class is sufficient.
6. Save and reopen the disposable test copy, then repeat representative checks. Record the results. Publish the exact reviewed demo only if the tests pass; do not publish the re-saved copy unless its contents have been reviewed again.

## Runtime validation results

| Test | Result |
|---|---|
| Packet Tracer file opens successfully | PASS |
| Devices and connections load correctly | PASS |
| OSPF adjacency and remote routes | PASS |
| DHCP lease renewal | PASS |
| Internal inventory access | PASS |
| Simulated external website access | PASS |
| Guest wireless connectivity and restrictions | PASS |
| SSH unavailable as intended | PASS |
| Save, reopen and representative retests | PASS |

Tests were performed using a disposable local copy of the sanitized demonstration. The published binary remains unchanged.

## Optional local-only security practice

Use a separate private copy. From each business router/switch console, configure a new local administrator and enable secret, generate fresh RSA keys, and restore `transport input ssh` under the applicable VTY ranges (retaining `login local` and `access-class IT-SSH in`). The [configuration references](../configs/README.md) contain placeholders and original policy context. Verify IT access and denied non-IT access. For authenticated Wi-Fi, configure new local-only wireless passwords on the guest APs and corresponding laptop profiles. Restore AP administration locally through the device controls if needed. Never distribute the resulting credential-bearing copy.

If Packet Tracer cannot open the re-encoded demo or tests fail, omit the binary and publish the documented original lab only. Keep the source file private.
