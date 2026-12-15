# Release status | December 14, 2026

**Release candidate 1.1 (documentation plus demonstration binary).** Network implementation and selected runtime validation are operator-reported complete, including four controlled troubleshooting exercises and selected post-reopen tests. The original lab and documentation are complete for the stated scope. Publication of the new demonstration file is gated on a local Packet Tracer open/retest.

- Historical source: December 6 audit of `gateway-supply-current(2).pkt`, 62 static checks recorded as PASS.
- Later changes: DHCP domain suffix `gateway.test` in six pools; four inactive ACLs removed. Verified in the final binary and publication references.
- Latest binary: `gateway-supply-current(5).pkt`, SHA-256 `d2e3b684484936547108f47504f8381c96db67237edb4c90f1f8067bcc080686`. Successfully decoded and reviewed; 25 grouped saved-state checks passed. All six sanitized IOS command sets match. No simulator rerun is claimed.
- No usable historical screenshots were recovered for publication; topology is a schematic. Runtime observations are written records, not screenshot-backed assertions.
- Original six planned fault exercises remain unverified as a set and are not counted as the four completed alternatives. Full original acceptance matrix is not certified.
- The original working `.pkt`, raw XML, and original credentials/keys are excluded. Only `packet-tracer/gateway-supply-demo.pkt` is allow-listed in `.gitignore`. The demo retains simulated endpoint MAC bindings to preserve the saved port-security behavior; text references omit learned bindings for rebuilding.
- Demo SHA-256: `9d177539a9ecbccf9f4abc8b2c449bef3da2c618cf2c23f0fed28f8e23bc2543`. 23 grouped static checks passed. SSH/VTY and AP web administration are disabled; guest Wi-Fi uses open authentication. The guest network is a simulation, not a recommended production configuration.