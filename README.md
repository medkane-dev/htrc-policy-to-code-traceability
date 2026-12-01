# HTRC Policy-to-Control Traceability Matrix & Governance Drift Audit

**Research Question:** *How does a legal concept such as non-consumptive research (*Authors Guild v. HathiTrust* Fair Use) become an executable architecture of permitted and prohibited information operations?*

## Verified Audit Scope
- **16 policy-to-control mappings** and **43 verified source file/line citations** audited directly against:
  - [HTRC Non-Consumptive Use Research Policy](https://www.hathitrust.org/the-collection/terms-conditions/non-consumptive-use-policy/)
  - [HTRC Data Capsule Terms of Use](https://www.hathitrust.org/the-collection/terms-conditions/data-capsule-terms-of-use/)
  - [*Authors Guild v. HathiTrust* (2d Cir. 2014)](https://opencasebook.org/documents/1593/)
  - Five public [`github.com/htrc`](https://github.com/htrc) repositories, including [`HTRC-DataCapsules`](https://github.com/htrc/HTRC-DataCapsules), [`htrc-feature-reader`](https://github.com/htrc/htrc-feature-reader), and [`torchlite-backend`](https://github.com/htrc/torchlite-backend).

## Key Findings
- **Firewall & Mode Isolation:** `MAINTENANCE` → `SECURE` switching (`VMMode.java`) and network egress blocking (`backend/iptables`) strictly enforce isolation in code.
- **Human Export Bottleneck:** Export gates (`releaseresults`, `resultrelease.py`) rely heavily on manual/Unicode review queues, creating ambiguity when researchers request to export dense neural embeddings or fine-tuned weights.
- **Governance Drift Vectors:** In-capsule raw text viewing, VNC screen capture, cross-session composition tracking, and oral/note disclosure remain policy-prohibited rather than technically blocked.

![Enforcement Layer Breakdown](charts/01_enforcement_layer_breakdown.png)
![Governance Drift Exposure](charts/02_governance_drift_exposure.png)
