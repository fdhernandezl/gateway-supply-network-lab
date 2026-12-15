# Configuration review and audit update

**Review date:** December 14, 2026 | **Scope:** historical audit, final saved-state review and sanitized publication references

## Result

The December 6 review of `gateway-supply-current(2).pkt` recorded 62/62 static checks as PASS, including saved running/startup equality on six IOS devices, all nine routed VLAN ACL attachments, SSH restrictions, addressing, PAT, OSPF configuration and server/AP settings. The [historical audit](archive/dec-06-audit-findings.md) and [check results](archive/dec-06-static-checks.json) are preserved as evidence of that version, not the latest binary.

The latest `gateway-supply-current(5).pkt` was successfully decoded and reviewed read-only on December 14. SHA-256: `d2e3b684484936547108f47504f8381c96db67237edb4c90f1f8067bcc080686`. Packet Tracer version: 9.0.0.0810. All 25 grouped [saved-state checks](final-saved-state-checks.json) passed, including matching running/startup on six IOS devices, normalized sanitized command equality on all six references, the six DHCP suffixes, removal of four unused ACLs, nine active attachments, all 17 wired links, selected server and AP settings, and the absence of NTP. This is not a new simulator run or a repetition of every historical check.

## Findings and disposition

| ID | Status | Finding and disposition |
| --- | --- | --- |
| A01 | Resolved in historical audit | HQ management ACL attachment corrected to HQ-MGMT-POLICY on G0/0.99. |
| A02 | Resolved; verified in final saved state | Removed inactive HQ-GUEST-IN, HQ-SALES-IN, HQ-FINANCE-IN and WH-GUEST-IN. The references contain no such definitions or attachments. |
| A03 | Resolved; verified in final saved state | Added domain-name gateway.test to HQ-SALES, HQ-FINANCE, HQ-IT, HQ-GUEST, WH-OPERATIONS and WH-GUEST. |
| A04 | Documented deviation | Five-minute VTY timeout and wired guest sticky port security. |
| A05 | Documented extension | Two LAN-connected guest APs and two wireless laptops. |
| A06 | Partial validation | Selected runtime tests and four alternate controlled exercises completed; the original full acceptance matrix and F01-F06 are not verified. |
| A07 | Publication restriction | Private binary and raw extraction are excluded; no private secrets or keys in text references. |
| A08 | Resolved for reviewed scope | Final running/startup, normalized IOS commands, wired links and selected server/AP settings verified. Wireless authentication details, selected GUI loading, wireless association and runtime behavior tests were successfully completed using a disposable local copy of the demonstration file.

NTP is not claimed: the final saved IOS configuration has no NTP client setup and all three server NTP services are disabled.

## Publication-reference checks

The [reference-check report](reference-checks.json) records structural checks on the six updated text files only: six correct DHCP suffixes and preserved DNS settings, removed rollback definitions, nine unchanged active attachments and policy rule contents, unchanged NAT and IT-SSH lists, and placeholder-only login secrets. The subsequent final saved-state comparison confirms the sanitized command sets match; neither static check series validates simulator behavior.

## Demonstration binary candidate

A separate credential-stripped file was produced from the audited working binary. 23 grouped [demo checks](demo-sanitization-checks.json) passed, including authenticated re-decoding, absence of inspected original secrets, matching running/startup configs, and preservation of all 17 wired connections. SSH transport and AP web administration are disabled and the guest WLANs are open. The historical audit remains applicable to the secured original, not to these intentional demo changes. GUI loading, wireless association and runtime behavior still require local validation. See [the publication gate](../packet-tracer/README.md).
