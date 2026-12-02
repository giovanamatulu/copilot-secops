# Power Platform Maker Guidelines (Sample)

Owner: Platform Governance Team
Version: 1.3
Review date: 2026-06-10

This is a fictional sample for testing the agent.

## Environments

- Build in the development environment. Production changes are deployed through solutions only.
- Personal productivity environment is for individual use. Do not build shared business processes there.

## Connections and connectors

- Use only connectors allowed by the environment data policy.
- The HTTP connector is blocked in production environments. Request an exception through the platform team.
- Production flows must use a service account or connection reference. Do not use personal connections for shared flows.

## Sharing

- Share apps and flows with security groups, not individual users.
- Limit co-owners to the minimum required. Every production asset must have at least two owners.

## Data

- Do not store Confidential or Restricted data in SharePoint lists accessible to broad audiences.
- Avoid hard-coding secrets in flows. Use environment variables and approved secret storage.

## Naming and documentation

- Use the pattern `<Project> - <Action>` for flows and `<Project> App` for apps.
- Document purpose, owner, data sources, and connectors in the solution description.

## Agents in Copilot Studio

- Require authentication for agents that access internal data.
- Attach only approved knowledge sources and actions.
- Test for prompt injection and data exposure before publishing.
- Register each agent with the platform team before sharing it beyond the team.
