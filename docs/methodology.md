# Methodology

This proposed methodology separates detection, investigation, remediation,
and verification. Thresholds, baselines, and response actions should be
selected for the system and data at hand; no universal values are prescribed.

## 1. Establish expectations

Document the input schema, feature meanings, acceptable quality constraints,
and the reference population or time window used for comparisons. Record
assumptions and the ownership of each monitored input.

## 2. Validate incoming data

Check structural and semantic properties such as schema compatibility,
required-field completeness, valid ranges, uniqueness where required, and
freshness. Preserve the validation result and the affected data or time
window.

## 3. Monitor for change

Compare selected feature and population summaries with the documented
baseline. Use quality checks and drift indicators as signals for investigation,
not as standalone proof of harmful model behavior. Track the scope of each
alert and the configuration that produced it.

## 4. Investigate and triage

Confirm the alert, inspect relevant data lineage and upstream changes, and
assess whether the observed change is expected. Record evidence, impact,
uncertainty, and the decision to remediate, monitor, or escalate.

## 5. Remediate under controls

Choose a corrective action appropriate to the diagnosed cause, such as
repairing an upstream data issue, updating a validated transformation, or
escalating for model review. Keep an audit trail and avoid silently changing
or discarding data.

## 6. Verify and learn

Re-run applicable checks and assess downstream model behavior using the
system's established validation process. Close the incident only when the
outcome is documented; otherwise retain or escalate it. Feed confirmed
findings back into the monitored constraints and runbooks.
