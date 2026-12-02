# Topic: Ticket Status

## Trigger phrases

- What is the status of my ticket
- Check ticket TKT-000123
- Where is my request
- Is my incident resolved yet
- Status of my access request
- Any update on my case

## Inputs

| Name | Type | Source | Validation |
|---|---|---|---|
| `TicketId` | Text | Question node, entity-free text | Must match `^TKT-\d{6}$` |
| `UserEmail` | Text | `User.Email` | Provided by platform |

## Nodes

1. **Condition**: if the message already contains a ticket ID, extract it. Otherwise continue.
2. **Question**: "Please enter your ticket ID, for example TKT-000123." Store in `Topic.TicketId`.
3. **Condition**: validate format using the regex in the flow and in the topic.
   - Invalid: message "That does not look like a valid ticket ID. The format is TKT followed by six digits." Allow one retry, then go to step 7.
4. **Action**: call flow `GetTicketStatus` with `TicketId` and `User.Email`.
5. **Condition**: `Found` output.
   - true: message with status summary (see template).
   - false: message "I could not find that ticket under your account. Check the ID, or I can escalate to the service desk." Set `Topic.Outcome = not_found`.
6. **Action**: call `LogInteraction` with `Topic = TicketStatus`, `Outcome`.
7. **Question**: "Is there anything else I can help with?" with options Yes / No, or offer escalation if retries failed.

## Response template

```
Ticket {TicketId}: {Title}
Status: {Status}
Priority: {Priority}
Assigned to: {AssigneeName}
Last update: {LastUpdate}
Note: {PublicNote}
```

## Security notes

- The flow filters by requester email. A valid ID that belongs to another user returns the same response as a missing ID, so ticket existence is not disclosed.
- Do not display internal notes or other users' names beyond the assignee.
- Do not ask the user for their email.
