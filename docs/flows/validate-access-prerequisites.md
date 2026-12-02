# Flow: ValidateAccessPrerequisites

Evaluates whether the signed-in user meets the documented prerequisites for a resource. It reports status only and never grants access.

## Trigger

When an agent calls the flow.

### Inputs

| Name | Type | Description |
|---|---|---|
| `ResourceKey` | Text | One of the fixed keys defined in AccessRequirements |
| `UserEmail` | Text | Signed-in user email from the agent |

### Outputs

| Name | Type | Description |
|---|---|---|
| `Success` | Boolean | False on technical error |
| `Eligible` | Boolean | True when all mandatory requirements are met |
| `ResourceName` | Text | Display name of the resource |
| `Results` | Text | JSON array string of `{description, met, howToFulfil}` |
| `NextStep` | Text | Instruction for the user |
| `Message` | Text | Generic message on error |

## Steps

1. **Initialize variable** `AllowedKeys` (Array): `["FINANCE","DATAWH","SPO_OWNER","PP_MAKER"]`.
2. **Condition**: `contains(variables('AllowedKeys'), triggerBody()?['text'])`. If false, respond `Success = true`, `Eligible = false`, `Message = 'Unknown resource.'`
3. **Scope: Try**
   1. **Get items** from AccessRequirements: Filter Query `ResourceKey eq '@{triggerBody()?['text']}'`.
   2. **Get items** from UserCompliance: Filter Query `UserEmail eq '@{toLower(triggerBody()?['text_1'])}'`, Top Count 1.
   3. **Condition**: if no compliance record, treat all requirements as not met and note "No compliance record found."
   4. **Select** over requirements. For each requirement, map `RequirementKey` to the matching column in the compliance record and produce `{description, met, howToFulfil}`.

      Mapping from `RequirementKey` to compliance column:

      | RequirementKey | Compliance column |
      |---|---|
      | MFA | MfaRegistered |
      | TRAINING | SecurityTrainingDone |
      | MANAGER_APPROVAL | ManagerApproval |
      | DEVICE_COMPLIANT | DeviceCompliant |

   5. **Compose** `Eligible`: all items where `Mandatory` is true have `met` equal to true.
   6. **Respond to the agent** with results serialized using `string()`.
4. **Scope: Catch**: respond with `Success = false` and a generic message.

## Production alternative

Replace the UserCompliance list with live checks:

| Requirement | Source |
|---|---|
| MFA registered | Microsoft Graph authentication methods |
| Device compliant | Intune compliance state |
| Training complete | Learning platform or training tracker |
| Manager approval | Approval flow or ITSM record |

When reading from Graph, use a dedicated app registration with the minimum read permissions and document consent in the governance runbook.

## Security controls

- Fixed key list prevents probing arbitrary names.
- User identity from the session, not from user input.
- Output contains the signed-in user's own state only.
- Read-only access for the flow connection.
