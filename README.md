# AI Automation Blueprint

Reference architecture for cloud based AI agents, CRM webhook pipelines (GoHighLevel, HubSpot, n8n), and low latency Voice AI workflows.

## Architecture Overview

```text
[CRM / Form Webhook]
        |
        v
[Ingestion API (Node.js / FastAPI)] --> [Job Queue (Redis / Cloud Worker)]
                                                |
                                                v
                                   [Compliance & Consent Gate]
                                   (Opt-in, DNC, Quiet Hours, HLR)
                                                |
                                                v
                                   [Context & Routing Workers]
                                   (Public Data + CRM Fields -> DB)
                                                |
                                                v
                                   [Human Approval Queue / CRM API]
                                   (Approve / Edit / Send -> Metrics Log)
