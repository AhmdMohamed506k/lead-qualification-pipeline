# AI Lead Qualification & Personalized Outreach Pipeline (n8n + Gemini)

An automated lead qualification and B2B outreach workflow built with **n8n**, **Google Gemini**, **Google Sheets**, and **Gmail**. It deduplicates incoming leads, scores and qualifies them, extracts company context from their website, logs structured records, sends tailored responses, and routes failures to a dedicated error-handling workflow.

## Architecture & Workflow Flow

1. **Form Trigger (`On form submission`)**: Captures incoming lead fields (`Full Name`, `Email`, `Company Website`, `Project Details`).
2. **Deduplication (`Get row(s) in sheet` → `Code in JavaScript` → `Check is duplicate`)**: Checks existing leads by email (with `Always Output Data` enabled) and skips duplicate submissions via `No Operation, duplicated lead` to avoid redundant model calls and duplicate emails.
3. **AI Qualification (`Message a model` → `Edit Fields` → `If`)**: Uses Gemini to return structured JSON (`qualification_status`, `lead_score`, `summary`, `outreach_message`), normalizes fields, and branches into `Qualified` vs. `Not Qualified`.
4. **Enrichment & Outreach (`Qualified` path)**:
   - Fetches the company website with `HTTP Request` and converts HTML to Markdown using `Markdown`.
   - Generates company insights and a personalized outreach email with a second Gemini node (`Message a model1`).
   - Appends the enriched record to the qualified leads Google Sheet and sends the outreach email via `Gmail`.
5. **Follow-Up & Logging (`Not Qualified` path)**:
   - Logs non-qualified leads to a separate Google Sheet and sends a polite follow-up/clarification email via `Gmail`.
6. **Global Error Handling (`Error handling` workflow)**:
   - Triggered via `Error Trigger` and linked in the main workflow settings (`errorWorkflow`) to send error notifications with workflow name, failed node, error message, and timestamp.

## Repository Structure

```text
.
├── README.md
└── workflows/
    ├── lead-qualification-pipeline.json
    └── error-handling.json
```

## Setup Instructions

1. **Import Workflows**: In n8n, import both `workflows/lead-qualification-pipeline.json` and `workflows/error-handling.json`.
2. **Configure Credentials**: Connect your own **Google Gemini API**, **Google Sheets OAuth2**, and **Gmail OAuth2** credentials to the corresponding nodes.
3. **Update Sheet & Notification Targets**: Replace placeholder sheet URLs/IDs and notification email addresses with your actual resources.
4. **Link Error Workflow**: Open the main workflow **Settings**, select the imported `Error handling` workflow under **Error Workflow**, and publish both workflows.

## Notes & Limitations

- Free-tier Gemini API keys have strict daily request limits (`HTTP 429` / quota limits may occur during heavy testing).
- Web scraping via `HTTP Request` depends on target site accessibility and may encounter anti-bot protections or timeouts on certain domains.