# Flow: LogInteraction

Writes a record to the InteractionLog list for reporting and auditing. It deliberately stores no message content.

## Trigger

When an agent calls the flow.

### Inputs

| Name | Type | Description |
|---|---|---|
| `ConversationId` | Text | `System.Conversation.Id` |
| `Topic` | Text | Topic name |
| `Outcome` | Text | answered, not_found, escalated, refused, error |
| `UserObjectIdHash` | Text | Optional hash of the user ID for aggregate reporting |

### Outputs

| Name | Type |
|---|---|
| `Success` | Boolean |

## Steps

1. **Condition**: `Outcome` is one of the allowed values. If not, set it to `error`.
2. **Create item** in InteractionLog:

   | Column | Value |
   |---|---|
   | Title | `ConversationId` |
   | Topic | `Topic` |
   | Outcome | `Outcome` |
   | UserHash | `UserObjectIdHash` |
   | LoggedAt | `utcNow()` |

3. **Respond to the agent**: `Success = true`. On error, `Success = false`. The agent continues the conversation regardless of log failure.

## Notes

- Avoid storing email or message text in the log. For individual-level investigation, use Dataverse transcripts and Purview, which have their own access controls and retention.
- The service account needs write access to this list only.
