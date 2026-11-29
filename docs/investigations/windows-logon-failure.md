# Investigation: Failed Windows Logon

# Summary

A small number of failed sign-in attempts were made against a dedicated, non-administrator test account on the isolated Windows-Target VM. Wazuh received an alert from agent windows-target, matched by rule ID 60122.
Lab context

    Endpoint: Windows 11 VM, agent windows-target
    SIEM: Wazuh
    Network: VMware Host-only lab network
    Test account: local test account 
    Test date: 2026/11/29

# Objective

Verify that a failed Windows sign-in is logged and that Wazuh receives and identifies the event.
Test procedure

    Confirmed the Windows agent was Active in Wazuh.
    Signed out of the normal Windows account.
    Made a few incorrect-password attempts against the dedicated test account, avoiding account lockout.
    Checked the resulting event in Wazuh.

![Wazuh alert for the failed Windows logon](../../screenshots/failed-logon-alert-redacted.png)

Fill these from the event details—do not guess:

    Event time and timezone: 8:59:10.701 | Sydney NSW (GMT+11) 
    Wazuh agent: windows-target
    Wazuh rule ID: 60122
    Rule description: Logon Failure - Unknown user or bad password
    Windows event channel: Security
    Windows event ID: 4625
    Account field: redacted test-account 
    Failure reason / logon type / source: authentication_failed, windows, windows_security 
    Evidence file: screenshots/failed-logon-alert-redacted.png
    
# Analysis

Wazuh showed a failed-logon alert associated with windows-target and rule 60122. This supports that the tested failure was collected and matched by a Wazuh rule.

What this does not establish: A failed-login alert alone does not show that the account was compromised, that the attempts came from an external attacker, or that repeated-attempt detection is configured. Only claim those conclusions if separate evidence supports them.

# Validation and limitations

- Confirm whether each failed attempt produced an event or whether events were grouped.
- Verify the exact Windows event ID and channel in the alert details or Event Viewer.
- Check the timestamp and timezone match the test window.
- This was a small manual lab test, not a test of production-scale detection or account-lockout controls.

# Outcome

    Detection result: Passed
    Reason: Wazuh received a failed-logon event from windows-target and generated an alert matching rule 60122 during the test. 
    Next step: Determine whether an existing Wazuh rule is sufficient; if creating a repeated-failure rule, validate it with positive and negative tests and document the rule logic separately.

# Safety and privacy

The test was performed only against a disposable local account in the isolated lab. No password is recorded here. Before publishing, inspect screenshots and exported events for credentials, personal data, host details, or other sensitive information and redact them.
