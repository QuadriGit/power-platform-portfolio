# Power Platform Portfolio: Olaide Olayanju

**Power Platform & Business Automation Engineer**, Lagos, Nigeria
[LinkedIn](https://linkedin.com/in/olaide-olayanju-95a294188) · mrolayanju@gmail.com

These are enterprise business apps I designed and delivered for a bank in 2026. They're built on **Power Apps (canvas), Power Automate and SharePoint Online**. Each one replaced an older app that was manual or kept failing, and each runs in production with real approvers.

> **Note:** this repository is sanitised for public viewing. Tenant IDs, site addresses, staff names and email addresses have been replaced with placeholders (`contoso.sharepoint.com`, `user1@contoso.com`, `00000000-…`). The code is shared to show how the apps are built. It isn't packaged for redeployment.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [CCB Portal](ccb-portal/) | Change Control Board: change requests, multi-stage approval, a PDF change document at every stage, post-deployment review, admin console | Power Apps · Power Automate · SharePoint · Word templates |
| [HR Requisition & Interviews](hr-requisition/) | Recruitment requisitions (HOD → HRBP → Head Business Advisory), talent acquisition tracking, panel interviews with signed score sheets compiled into a PDF pack | Power Apps · Power Automate · SharePoint · Outlook · Word |
| [UAT Sign-off](uat-signoff/) | Business units sign off user acceptance testing for each change. Infosec, IT Control and Service Assurance are mandatory | Power Apps · SharePoint |
| [Visitors Management v2](visitors-management/) | Front desk: guest booking with visitor codes, check-in and check-out with tags, host notifications, role-based views over 8,000+ visits | Power Apps (modern controls) · Power Automate · SharePoint |
| [Migration toolkit](migration/) | Moves in-flight and legacy SharePoint records (with files and approval history) into the new apps, safely and re-runnably | JavaScript · SharePoint REST |

## How the apps are built

```mermaid
flowchart LR
    U[Staff / approvers] -->|Power Apps| A[Canvas app]
    A -->|writes request, FlowState = Queued| L[(SharePoint lists)]
    O[Orchestrator flow<br/>runs every minute] -->|picks up Queued items| L
    O -->|creates approval steps,<br/>moves stage| L
    O -->|approval emails with deep links| M[Outlook]
    O -->|child flow| D[Word template → PDF]
    D --> Lib[(Document library)]
    A -->|Decide / Reassign / Export<br/>Power Apps-triggered flows| F[Action flows] --> L
```

Patterns used across the apps:

- **Queue-based orchestration.** The app never runs approval logic itself. It sets `FlowState = Queued`, and one orchestrator flow works out what to do next from the current stage and approval steps (Start / Advance / Rejected / Returned / Withdraw). Retries are safe, and an approval is never repeated.
- **Approval steps as rows.** Every approval is a row (approver, status, due date, comments, reassignment history), so the audit trail, SLA reminders and reassignment all come from the same data.
- **Approver matrix.** Routing rules live in a SharePoint list, so the business can change approvers without a code change.
- **Generated documents.** A Word template is filled and converted to PDF at each stage, saved to a per-request folder and attached to emails.
- **Role-scoped access.** Admins see everything. Everyone else sees only requests they raised, implement or approve.
- **Code-generated screens.** Screens are written as Python that produces Power Apps `pa.yaml` (see [`shared/pa_yaml.py`](shared/pa_yaml.py)), so layouts stay consistent and changes can be reviewed.
- **Solution-based flows.** Flow definitions are generated as JSON and packed into importable solutions with versioning.

## Repository layout

```
shared/               pa.yaml emitter and shared UI helpers (theme, cards, buttons, modern controls)
ccb-portal/           screens (src/) and Power Automate solution builders (flows/)
hr-requisition/       schema, flows, interview score-sheet flows, app screens
uat-signoff/          UAT sign-off app generator
visitors-management/  Visitors Management v2 app generator
migration/            browser-side SharePoint REST migration scripts
```

## Skills shown

Power Apps canvas (responsive containers, modern controls, galleries, people pickers, delegation-aware queries) · Power Automate (recurrence orchestrators, Power Apps triggers, child flows, approvals, Outlook HTML email, Word Online templates, error handling with scopes) · SharePoint Online (list design, indexing, REST API, document libraries) · ALM with solutions · data migration · Python · JavaScript
