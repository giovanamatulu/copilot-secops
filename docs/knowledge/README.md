# Knowledge Sources

## Source configuration

| Source | Type | Contents | Owner |
|---|---|---|---|
| Security and Compliance Library | SharePoint document library | Policies, checklists, guidelines | Knowledge owner |

Add the library URL as a SharePoint knowledge source in Copilot Studio. The agent respects the user's permissions on SharePoint content when the user is authenticated, so keep access aligned with the intended audience.

## Content standards

- One topic per document; use clear headings.
- Include document owner, version, and review date at the top.
- Prefer Word, PDF with real text, or Markdown converted to Word. Avoid scanned images.
- Use plain language and explicit rules ("must", "must not").
- Remove superseded versions from the library; keep them in an archive location outside the knowledge scope.

## Recommended library structure

```
Security and Compliance Library
├── Policies
│   ├── Information Security Policy v2.1.docx
│   ├── Data Classification Policy v1.4.docx
│   └── Access Control Policy v1.2.docx
├── Checklists
│   ├── Access Review Checklist v1.0.docx
│   └── Secure Development Checklist v1.1.docx
└── Guidelines
    └── Power Platform Maker Guidelines v1.3.docx
```

## Sample documents

The files below are fictional examples for testing. Replace them with your organization's approved content.

- [Information Security Policy (sample)](sample-information-security-policy.md)
- [Access Control Checklist (sample)](sample-access-control-checklist.md)
- [Power Platform Maker Guidelines (sample)](sample-power-platform-maker-guidelines.md)

## Review cadence

| Document type | Review frequency |
|---|---|
| Policies | Annually or after a significant incident |
| Checklists | Every six months |
| Guidelines | Every six months or after platform changes |
