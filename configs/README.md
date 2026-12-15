# Sanitized configuration references

These six IOS reference files are based on the saved-state exports from `gateway-supply-current(2).pkt`, audited December 6, 2026. I incorporated the later recorded cleanup: `domain-name gateway.test` in all six DHCP pools and removal of three unused HQ ACLs (`HQ-GUEST-IN`, `HQ-SALES-IN`, `HQ-FINANCE-IN`) and one unused warehouse ACL (`WH-GUEST-IN`). All nine active data ACL attachments, the IT SSH restrictions and the PAT list are retained. On December 14, all six reference command sets were compared against the final saved running configurations after redaction and omission of learned MAC bindings and comments. All matched. These remain sanitized references, not literal raw exports.

I replaced the local administrator name and credentials with explicit placeholders, omitted device serial/license identifiers and excluded embedded RSA key material. Learned sticky MAC bindings are omitted so a rebuild can learn its own endpoints; sticky learning and restrict mode are retained. AP administrator credentials and wireless keys are not included.

Before rebuilding, choose new local-only values for `REPLACE_WITH_LAB_ADMIN_USER`, `REPLACE_WITH_LAB_ADMIN_SECRET` and `REPLACE_WITH_LAB_ENABLE_SECRET`. Create VLAN definitions using the [addressing guide](../docs/addressing-and-port-map.md); Packet Tracer stores the VLAN database separately. Generate fresh RSA keys locally. Define ACLs before attaching them and use the console for policy changes. Do not paste these files blindly; some simulator defaults and exported commands vary by version.

See the [current audit](../docs/audit-findings.md) for the evidence boundary.

## Relationship to the public demonstration

These references describe the original secured implementation, not the deliberately credential-free demo. The demo removes the administrator and enable secrets entirely, clears RSA key material and disables SSH transport. The reference placeholders are instructions for a local rebuild, not actual authentication credentials.
