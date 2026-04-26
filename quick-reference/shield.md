# SHIELD — quick reference

## Summary

| Pillar    | Focus                                              |
|-----------|----------------------------------------------------|
| Sight     | Identity, access governance, recertification       |
| Harden    | Data classification, DLP design, Dataverse security|
| Inspect   | Risk-based security review before go-live          |
| Enforce   | Policy documentation, audit logging, compliance    |
| Lockdown  | Environment isolation, network controls, IP firewall|
| Defend    | Threat detection, incident response, feedback loop |

## Sight

Sight is about knowing who has access to what and ensuring that access remains appropriate over time. It covers Microsoft Entra ID integration, role-based access control, privileged access management, and periodic access recertification. You cannot secure what you cannot see.

## Harden

Harden reduces the attack surface by design. Data classification determines what protections apply. DLP policies control which connectors can share data. Dataverse security — row-level, column-level, and field-level — controls who can see and modify specific records. Hardening is proactive, not reactive.

## Inspect

Inspect applies risk-based security review before solutions reach production. Not every solution needs the same level of review. A personal productivity app and an enterprise integration handling sensitive data require fundamentally different assessment depths. Inspect scales review effort to match risk.

## Enforce

Enforce turns security decisions into documented, auditable policies. It covers policy documentation, audit logging configuration, and the collection of compliance evidence. When an auditor asks how Power Platform is secured, Enforce provides the answer.

## Lockdown

Lockdown provides defence in depth through environment isolation, network controls, and IP-based restrictions. It covers environment segmentation, virtual network integration, and IP firewall rules. Lockdown is the last line of defence when other controls are bypassed.

## Defend

Defend detects and responds to threats in the running platform. It covers threat detection, incident response procedures, and the feedback loop that takes lessons from incidents and feeds them back into improved security posture. Defend assumes that prevention will sometimes fail and prepares for that reality.
