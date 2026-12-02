# Topics

Each topic below is specified with trigger phrases, inputs, node sequence, and security notes. Recreate them in Copilot Studio under Topics. Trigger phrases are examples; the agent uses them for language understanding, not exact matching.

| Topic | Purpose | Uses flow | Knowledge |
|---|---|---|---|
| [Greeting](greeting.md) | Welcome and scope statement | None | No |
| [Ticket Status](ticket-status.md) | Show the user's ticket status | GetTicketStatus, LogInteraction | No |
| [Access Prerequisites](access-prerequisites.md) | Validate prerequisites for an access request | ValidateAccessPrerequisites, LogInteraction | No |
| [Maker Best Practices](maker-best-practices.md) | Guidance for Power Platform makers | LogInteraction | Yes |
| [Policy Lookup](policy-lookup.md) | Answers from internal policies and checklists | LogInteraction | Yes |
| [Escalate](escalate.md) | Route to a human team | LogInteraction | No |
| [Restricted Requests](restricted-requests.md) | Refuse unsafe requests | LogInteraction | No |
| [Fallback](fallback.md) | Out-of-scope and unrecognized input | LogInteraction | No |

Variables used across topics:

| Variable | Source | Notes |
|---|---|---|
| `User.Email` | Authentication | Supplied by the platform; never asked from the user |
| `System.Conversation.Id` | System | Used for log correlation |
| `Topic.Outcome` | Set by each topic | One of: answered, not_found, escalated, refused, error |
