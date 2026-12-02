# SharePoint List Schemas

Create these lists on the site referenced by `SCTA_SiteUrl`. Sample CSV files are provided in this folder for import.

## Tickets

| Column | Type | Notes |
|---|---|---|
| Title | Single line of text | Ticket title |
| TicketId | Single line of text | Format `TKT-` plus six digits; indexed, unique |
| RequesterEmail | Single line of text | Lowercase; indexed |
| Category | Choice | Access, Incident, Request, Compliance |
| Status | Choice | New, In Progress, Waiting for User, Resolved, Closed |
| Priority | Choice | Low, Medium, High, Critical |
| AssigneeName | Single line of text | Display name |
| LastUpdate | Date and time | |
| PublicNote | Multiple lines of text | Safe to show to requester |
| InternalNote | Multiple lines of text | Never returned by flows |

Index `TicketId` and `RequesterEmail` to avoid list view threshold issues on larger lists.

## AccessRequirements

| Column | Type | Notes |
|---|---|---|
| Title | Single line of text | Requirement description |
| ResourceKey | Choice | FINANCE, DATAWH, SPO_OWNER, PP_MAKER |
| ResourceName | Single line of text | Display name |
| RequirementKey | Choice | MFA, TRAINING, MANAGER_APPROVAL, DEVICE_COMPLIANT |
| Mandatory | Yes/No | |
| HowToFulfil | Multiple lines of text | Guidance shown to the user |

## UserCompliance

| Column | Type | Notes |
|---|---|---|
| Title | Single line of text | Display name |
| UserEmail | Single line of text | Lowercase; indexed |
| MfaRegistered | Yes/No | |
| SecurityTrainingDone | Yes/No | |
| ManagerApproval | Yes/No | |
| DeviceCompliant | Yes/No | |

In production, prefer live sources (Graph, Intune, training platform) over a maintained list.

## InteractionLog

| Column | Type | Notes |
|---|---|---|
| Title | Single line of text | Conversation ID |
| Topic | Single line of text | |
| Outcome | Choice | answered, not_found, escalated, refused, error |
| UserHash | Single line of text | Optional |
| LoggedAt | Date and time | |

## Permissions

| List | Agent owners | Service account | Users |
|---|---|---|---|
| Tickets | Read | Read | None |
| AccessRequirements | Edit | Read | None |
| UserCompliance | Read | Read | None |
| InteractionLog | Read | Contribute | None |

End users interact only through the agent and do not need direct access to the lists.
