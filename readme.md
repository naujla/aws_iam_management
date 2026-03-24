📘 Overview
This module automates the provisioning of AWS IAM users, login profiles, and policy attachments using a YAML‑driven source of truth. It is designed for organizations that prioritize:
- Least‑privilege IAM
- Repeatable identity lifecycle management
- Governance and compliance
- Multi‑account AWS environments
- Automation‑first IAM operations
The module reads a users.yaml file, creates IAM users, generates login profiles, attaches AWS managed policies, and optionally enforces MFA, permissions boundaries, and secure password delivery via PGP.
