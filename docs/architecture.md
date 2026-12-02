# Architecture

## Components

| Component | Technology | Responsibility |
|---|---|---|
| Agent | Microsoft Copilot Studio | Conversation, topic routing, generative answers, tool orchestration |
| Knowledge | SharePoint document library | Approved policies, checklists, and guidelines used for grounded answers |
| Actions | Power Automate flows | Ticket lookup, access validation, interaction logging |
| Data | SharePoint lists | Tickets, access requirements, user compliance state, interaction log |
| Identity | Microsoft Entra ID | User authentication and identity passed to the agent |
| Governance | Power Platform admin center | Environment, data policies, sharing and publishing controls |
| Audit | Microsoft Purview, Dataverse | Audit logs and conversation transcripts |

The SharePoint lists keep the sample portable. In production, replace them with the system of record: an ITSM connector for tickets, and Microsoft Graph or Intune for MFA registration and device compliance.

## Data flow

1. The user opens the agent in Microsoft Teams or another authenticated channel.
2. Entra ID authenticates the user. The agent receives the user's identity (display name, email, object ID).
3. The agent routes the message to a topic by trigger phrases, or answers from knowledge sources through generative answers.
4. When a topic needs data, it calls a Power Automate flow and passes validated inputs plus the signed-in user's email.
5. The flow queries the data source with a filter that includes the user's email, and returns a minimal response.
6. The agent formats the response. For every conversation outcome of interest, it calls `LogInteraction`.
7. Conversation transcripts are stored in Dataverse according to environment settings, and platform activity is available in Purview audit logs.

## Trust boundaries

| Boundary | Risk | Control |
|---|---|---|
| User to agent | Impersonation, unauthenticated use | Require Entra ID sign-in; restrict sharing to security groups |
| Agent to flow | Input tampering, privilege escalation | Typed inputs, regex validation, user email supplied by the platform and not by the user |
| Flow to data source | Over-fetching, injection in queries | Filter by requester, select only needed fields, no free-text concatenation without validation |
| Agent to knowledge | Outdated or unapproved content | Single curated library, owner per document, review cadence |
| Agent to model | Prompt injection, policy bypass | Scoped instructions, content moderation settings, refusal topic, test suite |
| Platform | Data exfiltration through connectors | Data policies limiting connectors to an approved set |

## Design decisions

- **Flows receive the requester identity from the platform.** The user is never asked to type their own email, which prevents lookups on behalf of someone else.
- **Responses are minimal.** The ticket flow returns status, priority, assignee display name, last update, and a public note. Internal notes are never selected.
- **The audit log excludes message text.** Transcripts already exist in Dataverse under platform retention and access controls. The custom log supports reporting without duplicating sensitive content.
- **Generative answers are limited to approved sources.** Web search and general model knowledge are disabled for policy questions so answers trace back to a document.
