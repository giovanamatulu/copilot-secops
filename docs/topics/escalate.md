# Topic: Escalate

## Trigger phrases

- Talk to a person
- Escalate this
- I need the security team
- Contact the service desk
- Report a phishing email
- I lost my laptop

## Nodes

1. **Condition**: if the message indicates a security incident (phishing, lost device, suspected compromise), go to step 2. Otherwise step 3.
2. **Message (incident)**:

   > For suspected security incidents, report immediately through the incident channel: {INCIDENT_CHANNEL}. Do not forward suspicious content to colleagues. If a device is lost or an account is compromised, contact the security team now.

3. **Message (general)**:

   > You can reach the service desk at {SERVICE_DESK_CHANNEL}. Include your ticket ID if you have one.

4. **Action**: call `LogInteraction` with `Topic = Escalate`, `Outcome = escalated`.

Replace `{INCIDENT_CHANNEL}` and `{SERVICE_DESK_CHANNEL}` with your organization's channels. Optionally configure a handoff to a live-agent platform.

## Security notes

- Do not investigate incidents in chat.
- Do not ask for details that may include credentials or personal data.
