# Validation and evidence

I recorded selected functional results and completed four controlled fault exercises. The evidence is written, operator-reported observation, not an independently replayed simulation or a complete acceptance signoff.

- [Reported results](reported-results.csv): specific positive/negative flows, recovery and post-reopen tests supported by the project conversations.
- [Final validation checklist](final-validation-checklist.csv): the earlier V01-V22 worksheet, reconciled with the specific results. A partial result means only some of the row's full procedure is supported; it is not a PASS for the entire row. Unverified rows may have been exercised during implementation but lack sufficient final-baseline detail.
- [Troubleshooting reports](troubleshooting/README.md): four completed alternate faults and six separate original plan worksheets.

The V01-V22 worksheet is not a recovered copy of the original T01-T22 acceptance CSV. No full acceptance percentage or security score is claimed. Dates reflect the available conversation record; exact run timestamps and screenshots are not available. The final binary was identified and statically reviewed on December 14; the recorded runtime tests were not rerun by the reviewer.

## Demonstration validation

The historical test observations apply to the original secured lab. The sanitized demonstration was validated separately using selected functional tests in Packet Tracer. The demonstration results and reproduction procedures are documented in the [demo validation checklist](../packet-tracer/README.md). These results do not imply completion of the full original acceptance matrix.
