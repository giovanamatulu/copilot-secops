# Topic: Policy Lookup

## Trigger phrases

- What is our password policy
- Can I store customer data on my laptop
- What is the data classification policy
- How long are logs retained
- What does the access control checklist say
- Who approves exceptions to the security policy

## Behavior

Uses generative answers restricted to the policy and checklist documents in the knowledge library.

## Nodes

1. **Generative answer** node, knowledge scoped to the SharePoint library.
2. **Condition**: answer returned. If not, message "The approved documents do not cover that. I can escalate to the security team." and set `Topic.Outcome = not_found`.
3. **Message**: add "Source: {document name}" when present.
4. **Action**: call `LogInteraction` with `Topic = PolicyLookup`.

## Security notes

- Do not interpret policy for exceptions. State what the document says and direct exception requests to the owner named in the document.
- Do not answer from content outside the library.
