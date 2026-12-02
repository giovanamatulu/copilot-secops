# Security and Compliance Triage Agent for Microsoft Copilot Studio

A conversational agent built with Microsoft Copilot Studio to support IT, governance, and security teams. It answers questions from approved internal sources, checks ticket status, validates access prerequisites through Power Automate flows, and guides makers on Power Platform best practices.

The agent is governed as a first-class asset: authentication through Microsoft Entra ID, connector and data policies in the Power Platform admin center (PPAC), conversation transcripts, and audit trail through Microsoft Purview.

> This repository contains design specifications, configuration guidance, sample data, and test scenarios. Copilot Studio agents are built and published in the Microsoft portals, so [BUILD.md](BUILD.md) describes the steps to recreate the solution in your own tenant. Portal labels change over time; verify them against the current Microsoft documentation.

## Objectives

- Reduce repetitive first-line questions to IT and security teams.
- Give employees and makers consistent answers based on approved policies and checklists.
- Return only the data the signed-in user is entitled to see.
- Keep the agent auditable, with clear ownership, controlled connectors, and traceable interactions.

## Capabilities

| Capability | Source | Mechanism |
|---|---|---|
| Policy and compliance questions | SharePoint document library | Knowledge source with generative answers |
| Ticket status lookup | SharePoint list (replaceable by ITSM connector) | Power Automate flow called by the agent |
| Access prerequisite validation | SharePoint lists (replaceable by Microsoft Graph or Intune) | Power Automate flow called by the agent |
| Maker best practices | Guidelines document | Knowledge source with generative answers |
| Escalation to a human team | Configured contact channel | Topic with handoff message and audit log |
| Interaction audit log | SharePoint list | Power Automate flow, no message content stored |

## Architecture

```mermaid
flowchart LR
    U[User in Teams or web] -->|Entra ID sign-in| A[Copilot Studio agent]
    A --> K[(Knowledge sources<br/>SharePoint library)]
    A -->|Tool call| F1[Flow: GetTicketStatus]
    A -->|Tool call| F2[Flow: ValidateAccessPrerequisites]
    A -->|Tool call| F3[Flow: LogInteraction]
    F1 --> L1[(Tickets list)]
    F2 --> L2[(AccessRequirements and UserCompliance lists)]
    F3 --> L3[(InteractionLog list)]
    A -.-> G[PPAC governance<br/>Managed Environment, data policies]
    A -.-> P[Microsoft Purview<br/>audit logs]
    A -.-> D[(Dataverse<br/>conversation transcripts)]
```

More detail is in [docs/architecture.md](docs/architecture.md).

## Repository structure

```
.
├── README.md
├── BUILD.md                         Deployment guide
├── LICENSE
├── docs/
│   ├── architecture.md              Components, data flow, trust boundaries
│   ├── agent-instructions.md        Agent description and system instructions
│   ├── governance.md                PPAC, authentication, DLP, audit, lifecycle
│   ├── topics/                      Topic definitions
│   ├── flows/                       Power Automate flow specifications
│   └── knowledge/                   Knowledge source guidance and sample documents
├── data/                            SharePoint list schemas and sample data
└── tests/                           Functional and security test scenarios
```

## Getting started

1. Read [docs/architecture.md](docs/architecture.md) and [docs/governance.md](docs/governance.md).
2. Follow [BUILD.md](BUILD.md) to provision the environment, lists, flows, knowledge, and agent.
3. Run the scenarios in [tests/](tests/) before publishing to any channel.

## Prerequisites

- Microsoft 365 tenant with Copilot Studio licensing
- A dedicated Power Platform environment (Managed Environment recommended)
- SharePoint site for knowledge and lists
- Permissions to create flows, connection references, and agents in the environment
- Entra ID permissions to configure agent authentication, if you use manual authentication

## Security principles

- Authenticate every user; do not publish the agent without sign-in required.
- Apply least privilege: flows filter by the signed-in user and return only necessary fields.
- Validate all flow inputs before they reach a query.
- Do not store message content in the audit log; record topic, outcome, and conversation ID only.
- Restrict connectors with data policies and review them on a schedule.

## License

Released under the [MIT License](LICENSE).
