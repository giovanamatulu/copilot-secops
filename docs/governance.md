# Governance

This document covers the governance controls for the agent itself. Menu names and availability depend on your tenant and licensing; confirm them against current Microsoft documentation.

## Environment strategy

| Environment | Purpose | Notes |
|---|---|---|
| Development | Build and iterate | Maker access, sample data only |
| Test | Validation with the test plan | Restricted testers, representative data |
| Production | Published agent | Managed Environment, change through solution import only |

Use solutions to move the agent, flows, and connection references between environments. Do not edit directly in production.

## Managed Environment

Enable Managed Environment for the production and test environments to gain sharing limits, usage insights, and weekly admin digests. Review sharing limits so the agent and its flows cannot be shared beyond intended groups.

## Authentication and access

| Control | Configuration |
|---|---|
| User authentication | Authenticate with Microsoft (Entra ID), require users to sign in |
| Channel | Microsoft Teams as the initial channel; add others only after review |
| Audience | Assign access to an Entra ID security group, not individual users |
| Conditional Access | Apply existing policies (MFA, compliant device) to the channel where supported |
| Flow connections | Use connection references and a dedicated service account for data access; document its permissions |
| Least privilege | The service account has read access to required lists and write access only to the InteractionLog list |

If you use manual authentication with your own Entra ID app registration, document the app ID, redirect URIs, scopes, and secret rotation owner in your internal runbook. Do not commit them to this repository.

## Actions and connectors

The agent can only call what is added to it, and flows can only use connectors allowed by data policies.

| Control | Configuration |
|---|---|
| Data policies (DLP) | Place SharePoint and Office 365 Users in the Business group; block HTTP and unapproved connectors for this environment |
| Tool inventory | Maintain the list of tools (flows, connectors) attached to the agent in [docs/flows/README.md](flows/README.md) |
| Change control | Adding a tool requires review by the agent owner and a security reviewer |
| Connection ownership | Connection references owned by the service account, reviewed quarterly |

## Interaction tracking and audit

| Source | What it provides | Owner |
|---|---|---|
| Copilot Studio analytics | Sessions, resolution, escalation, and topic usage | Agent owner |
| Conversation transcripts (Dataverse) | Message-level history for troubleshooting and review | Security team, restricted access |
| Microsoft Purview audit | Platform activity such as agent creation, edits, publishing, and sharing | Security team |
| InteractionLog list | Topic, outcome, timestamp, conversation ID for reporting | Agent owner |

Define retention for transcripts and logs in line with your privacy and records policies. The custom log intentionally stores no message content.

## Roles

| Role | Responsibility |
|---|---|
| Agent owner | Scope, instructions, topic and knowledge changes, test sign-off |
| Security reviewer | Approves new tools, connectors, and sharing changes |
| Knowledge owner | Keeps documents in the library current and approved |
| Platform admin | Environment, data policies, Managed Environment settings |

## Lifecycle

1. Propose the change with an issue describing scope and risk.
2. Build in development, export as a managed solution.
3. Run [tests/test-plan.md](../tests/test-plan.md) in the test environment.
4. Security reviewer approves.
5. Import into production and publish.
6. Review analytics and escalations monthly; review knowledge and permissions quarterly.

## Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Prompt injection bypasses instructions | Medium | High | Scoped tools, user-bound queries, refusal topic, security tests on every release |
| User sees another person's ticket | Low | High | Flow filters by platform-provided email; test case SEC-03 |
| Outdated policy answers | Medium | Medium | Document owners, review dates, version in file name |
| Sensitive data entered in chat | Medium | Medium | Instruction rule 4, user guidance, transcript access restriction |
| Over-permissioned service account | Low | High | Read-only except log list, quarterly review |
