# Topic: Access Prerequisites

## Trigger phrases

- What do I need to get access to the finance system
- Can I request access to the data warehouse
- Am I eligible for SharePoint site owner access
- Prerequisites for admin access
- What is missing for my access request

## Inputs

| Name | Type | Source | Validation |
|---|---|---|---|
| `ResourceKey` | Choice | Question node | Fixed list matching the AccessRequirements list |
| `UserEmail` | Text | `User.Email` | Provided by platform |

## Nodes

1. **Question (multiple choice)**: "Which resource do you need access to?" Options are loaded from a fixed list (for example: Finance System, Data Warehouse, SharePoint Site Owner, Power Platform Environment Maker). Store in `Topic.ResourceKey`.
2. **Action**: call flow `ValidateAccessPrerequisites` with `ResourceKey` and `User.Email`.
3. **Condition**: `Eligible` output.
   - true: message that prerequisites are met and the next step is to submit the request through the standard channel.
   - false: message listing each unmet prerequisite and how to fulfil it.
4. **Action**: call `LogInteraction` with `Topic = AccessPrerequisites`, `Outcome = answered`.
5. **Question**: offer to open a request or escalate.

## Response template

```
Access check for: {ResourceName}
Result: {Eligible: "All prerequisites met" | "Prerequisites missing"}

Requirements
- {RequirementDescription}: {Met | Not met}

Next step
{NextStep}
```

## Security notes

- The agent never grants access. It reports prerequisites only.
- Use a fixed choice list so users cannot probe for unknown resource names.
- Only the signed-in user's compliance state is evaluated.
