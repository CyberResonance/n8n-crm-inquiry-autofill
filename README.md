# CRM Inquiry Autofill (n8n)

Stop copying inquiries into a spreadsheet. Send any business inquiry (website form, email forwarder, chat) to a webhook; Gemini turns the free text into a structured lead, the workflow scores it, saves it to an **n8n Data Table** CRM and pings you on Discord.

Returning contacts are **updated, not duplicated** (matched by email).

```mermaid
flowchart LR
    W[POST /webhook/crm-inquiry] --> P[Build extraction prompt]
    M[Manual test: sample inquiry] --> P
    P --> G[Gemini extractor] --> V[Validate & score] --> F[Find existing lead by email] --> K{Known?}
    K -->|yes| U[Update lead]
    K -->|no| I[Insert lead]
    U --> A[Build alert]
    I --> A
    A --> D[Discord: lead alert]
    A --> R[Respond with the lead]
```

## What it extracts

name, company, email, phone, country, service (from your own list), budget, timeline, urgency (low / medium / high), a 1–2 sentence summary, a 0–100 lead score and a concrete next step.

Rules that keep the data clean:
- Fields typed into the form (name, email, company, phone) always win over AI guesses.
- Invalid emails are dropped; unknown services become `other`; the score is clamped to 0–100.
- The model is told to use `null` instead of inventing contact details. If its output can't be parsed, the lead is still saved with score 0 and the raw message.

## Setup

1. **Create the Data Table** in n8n (*Overview → Data tables → Create*) with these columns:
   `name, company, email, phone, country, service, budget, timeline, urgency, summary, next_step, source, status, raw_message, last_contact` (string) and `lead_score` (number).
2. Credentials: **Google Gemini (PaLM) API** ([get a key](https://aistudio.google.com/apikey)) and a **Discord Bot**.
3. **Workflows → Import from file** → [`CRM_Inquiry_Autofill.json`](CRM_Inquiry_Autofill.json), select the credentials, then:
   - in *Find Existing Lead*, *Update Lead* and *Insert Lead* replace `YOUR_DATA_TABLE_ID` with your table;
   - in *Discord: Lead Alert* replace `YOUR_DISCORD_SERVER_ID` / `YOUR_DISCORD_CHANNEL_ID` (n8n won't run until these are real);
   - in *Build Extraction Prompt* edit `SERVICES` to match what you sell.
4. **Test workflow** (sample inquiry), then activate and point your form at the webhook.

## Usage

```bash
curl -X POST https://<your-n8n>/webhook/crm-inquiry \
  -H "Content-Type: application/json" \
  -d '{"source": "website form", "name": "Anna", "email": "anna@example.com", "message": "We copy order emails into Sheets by hand. Can you automate it? Budget ~$1,500, 3 weeks."}'
```

Response: `{ "ok": true, "returning": false, "lead": { ...row... } }`.

## Development

[`generate_workflow.py`](generate_workflow.py) builds the JSON; `python test_workflow.py` runs 7 tests (structure, no secrets, form-vs-AI priority, sanitising bad values, unparseable model output, new vs returning alert).

## Costs and limits

- One Gemini 2.5 Flash call per inquiry (a fraction of a cent).
- Matching is by email only; inquiries without a valid email are always inserted as new leads.
- Treat the lead score as a sorting hint, not a decision.

## Status

Verified on 2026-10-27 on a self-hosted n8n with real Gemini calls and a real Data Table: the sample inquiry produced a complete lead (score 90, budget, timeline, phone and country extracted); a second run updated the same row instead of creating a duplicate. Discord sending was disabled for the test; 7 local tests passing.

## License

MIT, see [LICENSE](LICENSE). Built by [CyberResonance](https://cyberresonance.io).
