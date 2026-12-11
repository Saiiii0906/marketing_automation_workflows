# Marketing & Sales Automation

An AI-powered, modular marketing and sales automation system built with **n8n, Google Gemini, Ollama, Qwen3 8B, Gmail, and Google Sheets**.

The system automates prospect research, business qualification, personalized outreach generation, approval-controlled email execution, and inbound reply intelligence — while maintaining human oversight over external communication.

---

## Overview

VenturelyHub Marketing & Sales Automation is designed to reduce repetitive marketing and sales operations through intelligent workflow orchestration.

Instead of relying on manual prospect research, writing outreach emails, tracking execution, and interpreting incoming replies, the system uses specialized AI models and interconnected n8n workflows to streamline these activities.

The architecture follows three core principles:

- **AI-driven intelligence:** Automate research, analysis, personalization, and response interpretation.
- **Human-controlled execution:** No external outreach is sent without explicit approval.
- **Modular architecture:** Each workflow operates as an independent component with structured inputs and outputs.

> **Important:** This project is not a CRM. It does not replace or synchronize with VenturelyHub's existing CRM. Google Sheets is used strictly for workflow outputs, execution records, and operational auditing.

---

## System Architecture

The platform consists of four interconnected automation phases.

```mermaid
flowchart TD
    A["Target Organization"] --> B["Phase 1: Prospect Intelligence"]
    B --> C["Gemini Research Engine"]
    C --> D["Qwen3 8B Strategy Engine"]
    D --> E["Verified Prospect Intelligence"]
    E --> F["Phase 2: Outbound Generation"]
    F --> G["Personalized Email & LinkedIn Campaign"]
    G --> H["Evidence-Based Claim Validation"]
    H --> I["Human Approval"]
    I --> J["Phase 3: Outreach Execution"]
    J --> K["Approval & Duplicate Checks"]
    K --> L["Gmail Dispatch"]
    L --> M["Phase 4: Reply Intelligence"]
    M --> N["Inbound Reply Analysis"]
    N --> O["Qwen3 8B Classification"]
    O --> P["Suggested Response Strategy"]
    P --> Q["Human Review"]
    
    B -.-> R["Google Sheets Audit Store"]
    F -.-> R
    J -.-> R
    M -.-> R
```

### AI Architecture

The system uses a dual-model architecture with clearly separated responsibilities.

| Model | Responsibility |
|---|---|
| Google Gemini | Public research, web search, source attribution, factual extraction |
| Ollama – Qwen3 8B | Strategic analysis, service mapping, personalization, content generation, reply classification |

**Why this approach?**

Separating factual research from strategic reasoning helps reduce unsupported claims in generated marketing communication.

Gemini gathers evidence. Qwen3 uses that evidence to generate recommendations and communication drafts.

The strategic model is not supposed to invent new prospect facts.

---

## Core Automation Workflows

### 1. Prospect Intelligence

**Directory:** `01_prospect_intelligence/`

**Workflow:** `prospect_intelligence.json`

The foundational research and qualification engine.

**Process:**

1. Receives target organization information through a webhook.
2. Validates and sanitizes incoming data.
3. Uses Google Gemini to research the organization.
4. Extracts structured information with supporting source URLs.
5. Uses local Ollama/Qwen3 8B to evaluate commercial relevance.
6. Maps organizational requirements against VenturelyHub services.
7. Generates a structured intelligence report.
8. Stores execution results in Google Sheets.
9. Returns the structured response to the caller.

**Key outputs:**
- Organization profile
- Research findings and source URLs
- Strategic fit classification
- Relevant service mapping
- Recommended offers
- Personalization angles
- Potential objections

**Fit classifications:**

- HIGH
- MEDIUM
- LOW
- INSUFFICIENT_DATA

**Webhook:**

`POST /webhook/prospect-intelligence`

---

### 2. Outbound Generation

**Directory:** `02_outbound/`

**Workflow:** `outbound_generation.json`

Transforms verified prospect intelligence into personalized marketing communication.

**Process:**

1. Receives Phase 1 intelligence output.
2. Validates the required input structure.
3. Normalizes research findings and evidence.
4. Prepares a grounded generation prompt.
5. Uses local Qwen3 8B to generate personalized communication.
6. Validates generated claims against available prospect evidence.
7. Builds a structured campaign package.
8. Stores the output in Google Sheets.
9. Returns the generated campaign for human review.

**Generated deliverables:**

| Deliverable | Description |
|---|---|
| Email sequence | Four-touch personalized email campaign |
| LinkedIn sequence | Three-touch LinkedIn outreach campaign |
| Personalization analysis | Prospect-specific communication angles |
| Meeting pitch brief | Concise discussion and value proposition brief |

**Safety mechanism:**

Every generated campaign receives:

`approval_status: PENDING_REVIEW`

No automatic email sending takes place in this phase.

**Webhook:**

`POST /webhook/outbound-generation`

---

### 3. Outreach Approval & Execution

**Directory:** `03_outreach_execution/`

**Workflow:** `outreach_execution.json`

The controlled communication dispatch engine.

Its purpose is to ensure that only explicitly approved and validated outreach messages are sent.

**Process:**

1. Receives an approved outreach payload.
2. Validates approval status.
3. Checks claim verification status.
4. Validates recipient email syntax.
5. Verifies the approved message hash.
6. Checks the send key to prevent duplicate outreach.
7. Sends the approved message through Gmail.
8. Records execution details.
9. Returns the dispatch result.

**Important safeguards:**

- Requires `approval_status: APPROVED`.
- Requires `claims_validation_status: VERIFIED`.
- Checks approved message integrity.
- Implements duplicate-send protection.
- Sends the approved subject and body without AI rewriting.
- Records message IDs and execution status.

**Webhook:**

`POST /webhook/outreach-approval`

**Human approval is mandatory.**

The execution workflow does not independently generate or approve commercial communication.

---

### 4. Reply Intelligence

**Directory:** `04_reply_intelligence/`

**Workflow:** `reply_intelligence.json`

The inbound communication analysis engine.

It interprets incoming replies and generates structured recommendations for the next human action.

**Process:**

1. Receives inbound messages through a filtered Gmail Trigger.
2. Normalizes sender, subject, and message information.
3. Checks for previously processed messages.
4. Attempts to correlate the reply with previous outreach.
5. Removes quoted email history.
6. Applies deterministic safety checks.
7. Uses local Qwen3 8B for reply interpretation.
8. Classifies commercial intent.
9. Identifies buying signals, objections, and concerns.
10. Generates a suggested response strategy.
11. Stores the intelligence output in Google Sheets.

**Capabilities:**

- Reply intent classification
- Positive and negative response identification
- Buying signal detection
- Objection identification
- Follow-up recommendations
- Suggested response strategies
- Unsubscribe and complaint detection
- Human review recommendations

**Safety architecture:**

`send_allowed: false`

The workflow is designed for intelligence and recommendations, not autonomous replies.

It also separates complaint classification from unsubscribe intent and recommends manual suppression when appropriate.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Gemini | Factual research and information extraction |
| Ollama | Local AI inference |
| Qwen3 8B | Strategic analysis and content generation |
| Gmail API | Controlled outbound communication and inbound reply ingestion |
| Google Sheets API | Execution output and audit storage |
| JavaScript | Data transformation, validation, and business logic |
| Git & GitHub | Version control and workflow management |

---

## Repository Structure

```text
marketing_automation_workflows/
│
├── 01_prospect_intelligence/
│   ├── prospect_intelligence.json
│   └── README.md
│
├── 02_outbound/
│   ├── outbound_generation.json
│   └── README.md
│
├── 03_outreach_execution/
│   ├── outreach_execution.json
│   └── README.md
│
├── 04_reply_intelligence/
│   ├── reply_intelligence.json
│   └── README.md
│
├── lead_generation/
│   ├── Universal Lead Capture System.json
│   └── Lead Capture - Error Handler.json
│
├── docs/
│   ├── architecture.md
│   └── workflow-catalogue.md
│
└── README.md
```

---

## Installation & Setup

### Prerequisites

Before importing the workflows, ensure you have:

- [n8n](https://n8n.io/) installed and running.
- [Ollama](https://ollama.com/) installed.
- Google Gemini API access.
- Google Sheets API access.
- Gmail OAuth2 credentials.
- Git installed.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Saiiii0906/marketing_automation_workflows.git

cd marketing_automation_workflows
```

### Step 2: Set Up Ollama

Install Ollama and pull the required model:

```bash
ollama pull qwen3:8b
```

Start the Ollama service:

```bash
ollama serve
```

Verify that the model is available:

```bash
ollama list
```

The current workflows use the local Ollama API:

```text
http://127.0.0.1:11434/api/chat
```

Ensure that n8n can reach the Ollama endpoint. If n8n runs inside Docker, `127.0.0.1` refers to the container itself, not necessarily the host machine. Configure the appropriate host address or network connection.

### Step 3: Import n8n Workflows

1. Open your n8n instance.
2. Navigate to Workflows.
3. Select Import from File.
4. Import the required `.json` files.
5. Review node configurations and connections.
6. Configure credentials before testing.

### Step 4: Configure Credentials

Configure the following integrations inside n8n:

**Google Gemini**
- Create or configure a Gemini API credential.
- Assign it to the research workflow.

**Google Sheets**
- Configure Google Sheets OAuth2.
- Grant access to the required output spreadsheet.
- Verify the worksheet names.

**Gmail**
- Configure Gmail OAuth2.
- Grant the required email permissions.
- Verify the intended sender account.

**Ollama**
- Ensure the HTTP Request nodes can reach the Ollama API.
- Confirm that `qwen3:8b` is available.

Never commit API keys, OAuth tokens, passwords, or credential exports to GitHub.

### Step 5: Configure Google Sheets

The four core workflows use a shared spreadsheet as their output and audit layer.

Required worksheets:

| Worksheet | Purpose |
|---|---|
| Prospect Intelligence Outputs | Research and qualification results |
| Outbound Generation Outputs | Generated campaign packages |
| Outreach Execution Outputs | Email dispatch records |
| Reply Intelligence Outputs | Inbound reply analysis |
| System Events | Validation and operational events |

Create the worksheets with the column structures expected by the corresponding workflow nodes.

### Step 6: Test Before Activation

All four core workflows are exported as inactive.

Test each workflow independently using test payloads and verified credentials.

Do not activate production email execution until the approval, validation, and duplicate-protection mechanisms have been tested.

---

## Workflow API Reference

| Phase | Method | Webhook path |
|---|---|---|
| Prospect Intelligence | POST | `/webhook/prospect-intelligence` |
| Outbound Generation | POST | `/webhook/outbound-generation` |
| Outreach Execution | POST | `/webhook/outreach-approval` |
| Reply Intelligence | Gmail Trigger | Native Gmail integration |

The first three workflows expose HTTP webhook interfaces. Reply Intelligence currently uses a native Gmail Trigger rather than a production webhook interface.

### Example: Prospect Intelligence Request

```json
{
  "organization_name": "Example Startup Incubator",
  "website": "https://example.com",
  "location": "India",
  "organization_type": "Startup Incubator"
}
```

The request fields above illustrate the intended input concept. Refer to the individual workflow's validation and prompt nodes for the complete accepted contract.

### Example: Outbound Generation Request

```json
{
  "prospect_profile": {},
  "venturelyhub_analysis": {},
  "source_execution_id": "EXEC-P1-EXAMPLE"
}
```

The objects must contain the actual structured output from Phase 1.

### Example: Outreach Execution Request

```json
{
  "approval_status": "APPROVED",
  "claims_validation_status": "VERIFIED",
  "recipient_email": "recipient@example.com",
  "subject": "Exploring a Potential Collaboration",
  "message_body": "Hello, ...",
  "source_execution_id": "EXEC-P2-EXAMPLE",
  "approved_message_hash": "h_<validated-fnv1a64-hash>"
}
```

This is a structural illustration, not a guaranteed ready-to-send request. The message hash must be calculated according to the execution workflow's actual validation logic.

---

## Data Management & Auditability

Google Sheets provides persistent execution records without introducing another CRM.

Each phase maintains its own output worksheet.

The system follows these principles:

- Structured outputs for downstream processing.
- Execution IDs for traceability.
- Raw JSON preservation for reconstructibility.
- Centralized operational event logging.
- Non-blocking audit append handling where configured.

The audit spreadsheet should not be treated as a lead-management or deal-management database.

---

## Security & Human Oversight

The system incorporates several safeguards.

| Safeguard | Purpose |
|---|---|
| Input validation | Reject malformed or incomplete inputs |
| Evidence grounding | Reduce unsupported generated claims |
| Claim validation | Check generated content against prospect evidence |
| Approval enforcement | Prevent unapproved outreach |
| Message integrity | Verify approved message content |
| Duplicate protection | Reduce repeated email dispatch |
| Reply deduplication | Suppress previously processed messages |
| Deterministic safety checks | Handle opt-outs and sensitive replies |
| Audit logging | Preserve execution visibility |

**Operational limitation:** Duplicate suppression and execution auditing are not equivalent to guaranteed exactly-once delivery. External API failures and retries must still be monitored.

---

## Current Implementation Status

Based on the exported workflow files and repository documentation:

| Component | Implementation |
|---|---|
| Prospect Intelligence | Implemented |
| Outbound Generation | Implemented |
| Outreach Execution | Implemented |
| Reply Intelligence | Implemented |
| Gemini integration | Configured in Phase 1 |
| Ollama/Qwen3 integration | Used across AI-enabled phases |
| Google Sheets auditing | Configured across core phases |
| Gmail integration | Configured for execution and reply ingestion |
| Production activation | Not enabled for core phases |

All four core workflows currently have `active: false` in their exported JSON files.

The repository also contains legacy lead-capture workflows. These are separate from the four-phase intelligence architecture and require credential and architecture reconciliation before being considered production-ready.

---

## Future Roadmap

Potential extensions to the existing architecture include:

- Meeting and sales assistance intelligence.
- Marketing content intelligence.
- Campaign performance analytics.
- Advanced reporting and visualization.
- Improved workflow monitoring and alerting.
- More comprehensive integration testing.
- Automated regression testing for workflow changes.

These are planned extensions, not claims of currently implemented functionality.

---

## Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make changes to the relevant workflow or documentation.
4. Test the workflow in a safe n8n environment.
5. Submit a pull request with a clear description of the changes.

Please do not commit credentials, personal information, or production execution data.

---

## License

A license has not yet been specified for this repository. Please check the repository's license information before reusing or redistributing the project.

---

## Author

**SriSaiKiran K T**

- GitHub: [@Saiiii0906](https://github.com/Saiiii0906)
- LinkedIn: [SriSaiKiran Tambalkar](https://linkedin.com/in/srisaikiran-tambalkar-479773298)

---

*Built to make B2B marketing and sales operations more intelligent, structured, and human-controlled.*

**VenturelyHub — Building Ideas. Empowering Startups.**
