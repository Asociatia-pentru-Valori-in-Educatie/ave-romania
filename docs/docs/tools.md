# Tools we use

AVE Romania uses a small set of tools to run its programs and operations.

| Tool | What we use it for |
|---|---|
| **HubSpot** | CRM for contacts (teachers, principals, partners), email campaigns and Gala registrations |
| **Microsoft 365** | Email, Teams, documents and internal collaboration |
| **SharePoint** | Internal lists and trackers (e.g. schools, travel requests) |
| **Microsoft Forms** | Online forms for registrations, recommendations and internal requests |
| **Power Automate** | Automated approval flows (purchase requests, travel orders, expense reports) |
| **Asana** | Project and task management |
| **GitHub** | Documentation and versioning of our scripts and dashboards |

## How they connect

- Forms collect data, Power Automate routes it for approval and stores it in SharePoint.
- Gala registrations are cleaned and imported into HubSpot for communication with participants.
- Dashboards pull data from SharePoint, Asana and HubSpot to give the team an overview.

## Principles

- Personal data stays inside our secured tools (Microsoft 365, HubSpot) and never in this public repository.
- Automations are documented in [`processes/`](processes/).
