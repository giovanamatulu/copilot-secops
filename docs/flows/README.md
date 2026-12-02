# Power Automate Flows

Flows are called by the agent as tools. In Copilot Studio, add them to the agent as actions (flows that start with the trigger for calls from an agent). Trigger and action names in the designer may differ slightly by release.

## Tool inventory

| Flow | Purpose | Data source | Access |
|---|---|---|---|
| [GetTicketStatus](get-ticket-status.md) | Return status of the requester's ticket | Tickets list | Read |
| [ValidateAccessPrerequisites](validate-access-prerequisites.md) | Evaluate prerequisites for a resource | AccessRequirements, UserCompliance | Read |
| [LogInteraction](log-interaction.md) | Write an audit record | InteractionLog | Write |

## Common standards

- Create flows inside a solution; use connection references and environment variables for the site URL and list names.
- Name pattern: `SCTA - <Action>`.
- Every flow has a `Try` scope and a `Catch` scope. On failure, return `Success = false` and a generic error message with no internal details.
- Return the minimum fields needed by the agent.
- Turn on run history retention according to your policy, and avoid logging sensitive inputs in action outputs where secure inputs and outputs can be enabled.
- Owner and co-owner are the service account and the agent owner group.

## Environment variables

| Variable | Example | Description |
|---|---|---|
| `SCTA_SiteUrl` | `https://contoso.sharepoint.com/sites/SecurityCompliance` | SharePoint site hosting lists |
| `SCTA_TicketsList` | `Tickets` | Tickets list name |
| `SCTA_RequirementsList` | `AccessRequirements` | Requirements list name |
| `SCTA_ComplianceList` | `UserCompliance` | User compliance list name |
| `SCTA_LogList` | `InteractionLog` | Log list name |
