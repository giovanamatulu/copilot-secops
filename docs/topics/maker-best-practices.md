# Topic: Maker Best Practices

## Trigger phrases

- How should I secure my Power App
- Best practices for Power Automate flows
- Can I use the HTTP connector
- How do I share a flow safely
- Naming conventions for Power Platform
- Should I use my own connection in a production flow

## Behavior

Uses generative answers restricted to the maker guidelines document in the knowledge library (see [knowledge sample](../knowledge/sample-power-platform-maker-guidelines.md)).

## Nodes

1. **Generative answer** node with knowledge limited to the guidelines document and the policy library. General knowledge and web search disabled.
2. **Condition**: if an answer was returned, set `Topic.Outcome = answered`; otherwise `not_found` and message "I could not find guidance on that in the approved documents. I can escalate to the platform team."
3. **Action**: call `LogInteraction` with `Topic = MakerBestPractices`.
4. **Question**: ask whether the answer helped (Yes / No). If No, offer escalation.

## Security notes

- Answers must reference a document name.
- Do not provide steps that change data policies, bypass approvals, or use unapproved connectors.
