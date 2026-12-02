# Topic: Fallback

## Trigger

System topic: Fallback (unrecognized input) and out-of-scope requests.

## Nodes

1. **Condition**: if this is the first fallback in the conversation, ask the user to rephrase and list supported areas.
2. **Condition**: if second consecutive fallback, go to the Escalate topic.
3. **Action**: call `LogInteraction` with `Topic = Fallback`, `Outcome = not_found`.

## Message

> I did not understand that, or it is outside what I can help with. I support security and compliance questions, ticket status, access prerequisites, and Power Platform best practices. Could you rephrase?
