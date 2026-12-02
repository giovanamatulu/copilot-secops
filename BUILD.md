# Build and Deployment Guide

This guide recreates the Security and Compliance Triage Agent in your own Microsoft 365 tenant. Portal menus change between releases, so use the steps as a sequence and confirm labels against current Microsoft documentation.

Estimated effort: one to two days for a first deployment including testing.

## 1. Prerequisites

- [ ] Copilot Studio licensing for the builders and the intended users
- [ ] Permission to create environments, or a development environment assigned to you
- [ ] SharePoint site for lists and the knowledge library
- [ ] A service account for flow connections (licensed for Power Automate as required)
- [ ] Entra ID security groups: `SCTA-Owners`, `SCTA-Testers`, `SCTA-Users`
- [ ] Agreement on the incident channel, service desk channel, and security team channel to place in topics

## 2. Prepare the environment (Power Platform admin center)

1. Create development, test, and production environments. Use Dataverse in each, since conversation transcripts and solutions depend on it.
2. Enable Managed Environment on test and production.
3. Review or create a data policy for each environment:
   - Business group: SharePoint, Office 365 Users, Microsoft Teams
   - Blocked: HTTP, and any connector not required
4. Restrict who can create agents and flows in production to administrators and the deployment pipeline.
5. Confirm that audit logging is enabled in Microsoft Purview and that the security team can search for Power Platform and Copilot Studio events.

## 3. Create the SharePoint site and lists

1. Create a site, for example `SecurityCompliance`, with restricted membership.
2. Create the lists described in [data/sharepoint-lists.md](data/sharepoint-lists.md): Tickets, AccessRequirements, UserCompliance, InteractionLog.
3. Import the sample CSV files from [data/](data/) into the matching lists. Replace the sample emails with your test accounts.
4. Index `TicketId`, `RequesterEmail`, and `UserEmail`.
5. Set list permissions as in the schema document.

## 4. Create the knowledge library

1. In the same site, create the document library `Security and Compliance Library` with the folder structure in [docs/knowledge/README.md](docs/knowledge/README.md).
2. Upload your approved documents. For a first test, convert the three sample documents in [docs/knowledge/](docs/knowledge/) to Word or PDF and upload them.
3. Confirm that members of `SCTA-Users` have read access to the library.

## 5. Create the solution and flows

1. In the development environment, create a solution named `SecurityComplianceTriageAgent` with a publisher of your choice.
2. Add environment variables from [docs/flows/README.md](docs/flows/README.md) and set the current values.
3. Create the three flows inside the solution, following the specifications:
   - [GetTicketStatus](docs/flows/get-ticket-status.md)
   - [ValidateAccessPrerequisites](docs/flows/validate-access-prerequisites.md)
   - [LogInteraction](docs/flows/log-interaction.md)
4. Use connection references for SharePoint, bound to the service account.
5. Test each flow from the flow test pane using the flow tests in [tests/test-plan.md](tests/test-plan.md).
6. Add the agent owner group as co-owner of each flow.

## 6. Create the agent (Copilot Studio)

1. Open Copilot Studio, select the development environment, and create a new agent. Add it to the solution.
2. Set the name and description from [docs/agent-instructions.md](docs/agent-instructions.md).
3. Paste the instructions block into the Instructions field.
4. Settings:
   - Authentication: Authenticate with Microsoft, require sign-in
   - Generative AI: turn off web search and general knowledge; keep answers limited to configured knowledge
   - Content moderation: High
   - Record conversation transcripts according to your retention policy
5. Add knowledge: select SharePoint and add the library URL. Wait for indexing to complete before testing.
6. Add tools: add the three flows as actions. Write a clear description for each so the agent understands when to use it, and set input descriptions (for example, "Ticket ID in the format TKT-000123").
7. Create topics from [docs/topics/](docs/topics/):
   - Greeting, Ticket Status, Access Prerequisites, Maker Best Practices, Policy Lookup, Escalate, Restricted Requests, Fallback
   - In each topic, use the trigger phrases listed, build the node sequence, and set `Topic.Outcome` where specified
   - Bind `User.Email` and `System.Conversation.Id` to the flow inputs; never ask the user for their email
8. Replace the placeholders `{INCIDENT_CHANNEL}`, `{SERVICE_DESK_CHANNEL}`, and `{SECURITY_TEAM_CHANNEL}` in the topics.
9. Use the Test panel to run through the scenarios while building.

## 7. Governance configuration

Complete the controls in [docs/governance.md](docs/governance.md):

- [ ] Sharing limited to `SCTA-Testers` during testing, then `SCTA-Users`
- [ ] Only approved channels enabled (start with Microsoft Teams)
- [ ] Tool inventory in [docs/flows/README.md](docs/flows/README.md) matches the agent
- [ ] Transcript access restricted to the security team
- [ ] Owners, reviewers, and review cadence recorded

## 8. Test

1. Export the solution from development as managed and import it into the test environment. Set the environment variables and connection references.
2. Publish the agent in the test environment and share with `SCTA-Testers`.
3. Run all scenarios in [tests/test-plan.md](tests/test-plan.md) and record results.
4. Fix defects in development, re-export, and re-run the full plan.
5. Obtain security reviewer approval.

## 9. Release

1. Import the approved managed solution into production.
2. Set production environment variables and connection references.
3. Publish the agent, enable the Teams channel, and share with `SCTA-Users`.
4. Verify authentication and a smoke test (FN-01, FN-02, SEC-03, SEC-13).
5. Confirm that audit events appear in Purview and records appear in InteractionLog.

## 10. Operate

| Activity | Frequency | Owner |
|---|---|---|
| Review analytics, escalations, and unanswered questions | Monthly | Agent owner |
| Review InteractionLog for refusals and errors | Monthly | Agent owner |
| Review knowledge documents and owners | Quarterly | Knowledge owner |
| Review permissions, connections, and service account | Quarterly | Security reviewer |
| Re-run security tests after any change | Every release | Agent owner |

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Agent answers from outside the library | General knowledge or web search enabled | Disable both in generative AI settings |
| Knowledge answers are empty | Indexing incomplete or no user permission | Wait for indexing; check SharePoint permissions of the signed-in user |
| Flow is not offered as a tool | Flow not in the solution or wrong trigger | Recreate with the agent trigger inside the solution |
| Ticket lookup always returns not found | Email case or column mismatch | Store emails lowercase; check internal column names |
| Flow fails in test only | Connection reference not set | Set connection references after import |
| Users cannot open the agent | Not in sharing group or channel not enabled | Check group membership and channel configuration |
