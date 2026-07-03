# Architecture Diagram — OrthoNow Lead Pipeline

## Mermaid Diagram

```mermaid
flowchart TD
    A["🖥️ Landing Page<br/>(index.html)"] -->|"HTTPS POST<br/>/api/v1/leads"| B["⚙️ Backend API<br/>(Node.js / Express)"]

    B -->|"Validate payload"| B
    B -->|"Search by phone<br/>crm/v3/objects/contacts/search"| C{"Contact<br/>exists in<br/>HubSpot?"}

    C -->|"Yes"| D["📝 PATCH Contact<br/>Update lead info"]
    C -->|"No"| E["➕ POST Contact<br/>+ Create Deal"]

    D --> F["✅ HubSpot CRM<br/>Contact + Deal Record"]
    E --> F

    F --> G["📬 Enqueue WhatsApp Job<br/>(Message Queue)"]
    G --> H["📱 Karix WhatsApp API<br/>Send template message"]
    H --> I["👤 Patient receives<br/>confirmation (SLA: 2 min)"]

    B -->|"Server-side hit<br/>Measurement Protocol"| J["📊 GA4"]
    A -->|"Client-side<br/>dataLayer.push()"| K["🏷️ Google Tag Manager"]
    K --> J

    J -->|"Key Event synced"| L["💰 Google Ads<br/>Conversion Import"]
    L -->|"Smart Bidding<br/>optimization signal"| M["🎯 Ad Auctions<br/>optimized toward<br/>booking_completed"]

    G -.->|"Failure"| N["🔁 Retry Queue<br/>(exponential backoff)"]
    N -.->|"Exhausted"| O["☠️ Dead Letter Queue"]
    O -.->|"Alert"| P["🚨 PagerDuty / Slack<br/>+ Manual Coordinator Follow-up"]

    B -.->|"Log every attempt"| Q["📋 Structured Logs<br/>(correlation ID per booking_id)"]
    Q -.-> R["📈 Monitoring Dashboard<br/>(latency, error rate, queue depth)"]
    R -.->|"Threshold breach"| P

    style A fill:#12302C,color:#fff
    style F fill:#2E8B7A,color:#fff
    style I fill:#8FE3C7,color:#12302C
    style L fill:#E85B3B,color:#fff
    style O fill:#C8492D,color:#fff
    style P fill:#E85B3B,color:#fff
```

## How to Render This Diagram

This Mermaid diagram renders automatically in:
- GitHub (natively, when viewing this `.md` file in a repository)
- GitLab
- Notion, Obsidian, and most modern Markdown viewers
- [mermaid.live](https://mermaid.live) — paste the code block above to view/export it interactively

## Legend

| Shape/Color | Meaning |
|---|---|
| Dark teal box | Client-facing entry point (Landing Page) |
| Green box | System of record (HubSpot CRM) |
| Light green box | End-user-facing outcome (WhatsApp confirmation delivered) |
| Coral box | Conversion/monetization layer (Google Ads) |
| Red box | Failure/incident path (Dead Letter Queue, Alerts) |
| Dashed arrows | Failure/monitoring paths (not part of the happy path) |
| Solid arrows | Primary, happy-path data flow |

## PNG Export

A static PNG rendering of this diagram (`Architecture-Diagram.png`) is generated alongside this file for viewers without Mermaid rendering support (e.g., printing, PDF export, or embedding in non-Markdown-aware tools such as email or Slack). If it is missing or out of date, regenerate it from the Mermaid source above using the Mermaid CLI:

```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i Architecture-Diagram.md -o Architecture-Diagram.png -b transparent
```

or by pasting the code block into [mermaid.live](https://mermaid.live) and using its "Export PNG" button.
