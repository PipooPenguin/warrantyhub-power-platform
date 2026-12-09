# WarrantyHub
Dealer & Customer Support Center

WarrantyHub is a Power Platform support application for warranty registration, dealer enquiries and customer issues. It replaces manual ticket tracking with a shared work queue, SLA deadlines and a ticket history.

## Demo

[Watch the WarrantyHub walkthrough on YouTube](https://youtu.be/UcKBKxZUd34)

[![WarrantyHub Work Queue — click to watch the demo](screenshots/work-queue.png)](https://youtu.be/UcKBKxZUd34)

## What it does

- **Power Apps:** Work Queue, Ticket Detail and Administration screens for support staff.
- **Power Automate:** Converts Microsoft Forms submissions into SharePoint tickets, calculates deadlines, sends acknowledgements and escalates urgent cases.
- **SharePoint Online:** Stores tickets, dealers, products, simulated warranty registrations, SLA policies and ticket activities.
- **Microsoft Forms:** Collects enquiries from dealers and customers.

## Application screens

### Ticket detail

The ticket workspace brings together warranty verification, dealer certification, similar resolved cases, root cause, resolution notes and activity history.

![Ticket detail showing a missing warranty registration and decision support](screenshots/ticket-detail.png)

### Administration

Support administrators can configure SLA targets by priority and maintain dealer and product reference data without changing the intake flow.

![Administration screen displaying editable SLA targets](screenshots/administration.png)

## Workflow

```mermaid
flowchart LR
    A[Microsoft Forms] --> B[Claim Intake]
    B --> C[(SupportTickets)]
    C <--> D[Power Apps]
    C --> E[SLA Monitor]
    E --> F[Escalation email]
    E --> G[(TicketActivities)]
```

The intake flow maps business impact to priority, reads the corresponding SLA policy and creates a ticket with both response and resolution deadlines. A confirmation email is then sent and the notification action outcome is recorded.

The SLA Monitor runs on weekdays. It finds unresolved, un-escalated tickets with a resolution deadline within the next hour or already past. Each escalation sends a notification, records the escalation time and writes a ticket activity.

<details>
<summary>Microsoft Forms — dealer issue submission</summary>

![Dealer Issue Form in Microsoft Forms](screenshots/dealer-issue-form.png)

</details>

<details>
<summary>Power Automate — Claim Intake</summary>

![Claim Intake flow with priority mapping, SLA lookup, ticket creation and email handling](screenshots/claim-intake-flow.png)

</details>

<details>
<summary>Power Automate — SLA Monitor</summary>

<img src="screenshots/sla-monitor-flow.png" alt="SLA Monitor flow showing escalation, ticket update and activity logging" width="420">

</details>

## SharePoint data model

The following ERD is based on the six SharePoint data-source definitions in the exported canvas app. The lines show logical relationships through matching business keys, not SharePoint-enforced foreign keys. Only the fields relevant to each relationship and the support workflow are shown.

```mermaid
erDiagram
    Dealers o|..o{ SupportTickets : "DealerCode"
    Dealers o|..o{ Warranties : "DealerCode"
    Products o|..o{ Warranties : "SKU to Title"
    Warranties o{..o{ SupportTickets : "SerialNumber match"
    SlaPolicies o|..o{ SupportTickets : "Title to Priority"
    SupportTickets ||..o{ TicketActivities : "Title"

    SupportTickets {
        int ID PK
        string Title "Ticket reference"
        string Subject
        string DealerCode
        string SerialNumber
        string Priority
        string Status
        datetime SubmittedAt
        datetime FirstResponseDueAt
        datetime ResolutionDueAt
        string VerificationStatus
        string NotificationStatus
    }

    Dealers {
        int ID PK
        string DealerCode
        string Title "Dealer name"
        string TierSeed
        string StatusSeed
    }

    Products {
        int ID PK
        string Title "Product key"
        string ProductName
        string Category
        number WarrantyMonths
    }

    Warranties {
        int ID PK
        string SerialNumber
        string SKU
        string DealerCode
        string ExpirationDate
        number RegisteredWarrantyMonths
        string Status
    }

    SlaPolicies {
        int ID PK
        string Title "Priority"
        number FirstResponseHours
        number ResolutionHours
    }

    TicketActivities {
        int ID PK
        string Title "Ticket reference"
        string Action
        string PreviousStatus
        string NewStatus
        datetime OccurredAt
    }
```

Dealer and warranty records are matched rather than assumed to exist for every ticket. A missing or ambiguous serial number should be reviewed manually. Warranty registration records are simulated; there is no live vendor warranty API.

## SLA and decision support

Priority is derived from the issue's business impact. The intake flow reads the configured first-response and resolution hours from `SlaPolicies` and adds them to the submission timestamp (elapsed hours, not a business-hours calendar).

The configured demo policies are:

| Priority | First response | Resolution |
|---|---:|---:|
| High | 1 h | 4 h |
| Medium | 4 h | 24 h |
| Low | 8 h | 48 h |

The monitor distinguishes **At Risk** from **Breached** based on the resolution deadline. Support staff can use the dealer, product and warranty data to investigate the issue and determine the appropriate resolution; the application does not replace their judgment.

## Access and reliability

The intended access model separates external form submitters from internal support staff and administrators. Enforce access at the SharePoint list level and configure the app and flow connections with appropriate permissions.

If a matching SLA policy is missing, the intake flow terminates rather than creating a ticket with undefined deadlines. Notification status and email action failure details are stored on the ticket. Failed runs can be investigated in Power Automate run history.

## Source packages

| Package | Purpose |
|---|---|
| [Power Apps — Support Center](power-apps/WarrantyHub-Support-Center.zip) | Canvas app |
| [Power Automate — Claim Intake](power-automate/Claim-Intake.zip) | Forms intake, SLA deadlines and acknowledgement |
| [Power Automate — SLA Monitor](power-automate/SLA-Monitor.zip) | Scheduled escalation and activity logging |

Import the packages into your own Power Platform environment and reconnect the SharePoint lists and Microsoft Forms trigger. Review environment-specific configuration before enabling either flow. SharePoint data and Forms responses are not included in this repository.
