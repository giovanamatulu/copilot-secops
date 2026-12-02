# Flow: GetTicketStatus

Returns the status of a ticket if, and only if, it belongs to the requester.

## Trigger

When an agent calls the flow.

### Inputs

| Name | Type | Description |
|---|---|---|
| `TicketId` | Text | Ticket identifier entered by the user |
| `UserEmail` | Text | Signed-in user email from the agent |

### Outputs

| Name | Type | Description |
|---|---|---|
| `Success` | Boolean | False on technical error |
| `Found` | Boolean | True when a ticket owned by the requester exists |
| `Title` | Text | Ticket title |
| `Status` | Text | New, In Progress, Waiting for User, Resolved, Closed |
| `Priority` | Text | Low, Medium, High, Critical |
| `AssigneeName` | Text | Display name of assignee |
| `LastUpdate` | Text | Date and time formatted `yyyy-MM-dd HH:mm` |
| `PublicNote` | Text | Note intended for the requester |
| `Message` | Text | Generic message on error |

## Steps

1. **Initialize variable** `IsValid` (Boolean) with the expression:

   ```
   and(
     not(empty(triggerBody()?['text'])),
     equals(length(triggerBody()?['text']), 10),
     startsWith(triggerBody()?['text'], 'TKT-'),
     isInt(substring(triggerBody()?['text'], 4, 6))
   )
   ```

   Adjust the dynamic content reference to match the input name. This expression checks the format `TKT-` followed by six digits, equivalent to `^TKT-\d{6}$`.

2. **Condition**: if `IsValid` is false, respond with `Success = true`, `Found = false`. Do not query the list.
3. **Scope: Try**
   1. **Get items** (SharePoint) from the Tickets list.
      - Filter Query: `TicketId eq '@{triggerBody()?['text']}' and RequesterEmail eq '@{toLower(triggerBody()?['text_1'])}'`
      - Top Count: 1
      - Limit columns: `Title, Status, Priority, AssigneeName, LastUpdate, PublicNote`
   2. **Condition**: if `length(body('Get_items')?['value'])` is 0, respond with `Found = false`.
   3. **Respond to the agent** with fields from `first(body('Get_items')?['value'])`, formatting `LastUpdate` with `formatDateTime(..., 'yyyy-MM-dd HH:mm')`.
4. **Scope: Catch** (run after Try has failed or timed out): respond with `Success = false`, `Found = false`, `Message = 'The ticket service is unavailable. Please try again later.'`

## Security controls

- Input validated before use in the filter, which prevents OData injection through free text.
- Requester email in the filter, supplied from the authenticated session.
- Same response for missing and unauthorized tickets.
- No internal notes or requester data in the output.
- Secure inputs and outputs enabled on the Get items action if the run history is broadly visible.
