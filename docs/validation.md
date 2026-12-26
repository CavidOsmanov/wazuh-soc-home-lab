# Rule validation checklist

1. Record the Wazuh manager version and confirm which built-in rule matches a failed SSH event.
2. Run `/var/ossec/bin/wazuh-logtest` on the manager and submit representative failed authentication events.
3. Confirm the event matches the expected base rule (the sample assumes ID `5710`). If not, consult the installed ruleset and adapt the child rule before proceeding.
4. Submit enough same-source failures within the configured timeframe to test the frequency condition.
5. Confirm the local rule ID `100100` appears in the decoded rule result.
6. Restart the manager after deploying validated configuration, then confirm the expected alert appears for new lab events.
7. Record false positives, field availability, and any version-specific adjustments.

Do not test with real credentials or third-party hosts. Validation must use synthetic events or a system you control.
