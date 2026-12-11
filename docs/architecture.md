# Architecture

The diagram shows a conceptual flow, not a deployed system. Components may be
implemented in one service or several, provided that the data flow and
operational responsibilities remain traceable.

## Components

- **Production data** supplies the inputs to be checked.
- **Quality and drift monitoring** applies documented constraints and
  comparisons with a selected baseline.
- **Triage and investigation** reviews signals alongside lineage and upstream
  changes; an alert is not itself a diagnosis.
- **Remediation** applies an approved response or escalates when evidence is
  insufficient.
- **Verification and audit** records re-checks, downstream validation, and the
  final disposition.

## Data flow

Data is checked before downstream use. Monitoring findings are sent to
investigation, which selects a controlled response. The result is verified and
recorded, and validated findings can inform future monitoring configuration.
Remediation should not bypass verification or required production controls.

![Conceptual production data quality and drift remediation workflow](../figures/architecture-diagram.png)
