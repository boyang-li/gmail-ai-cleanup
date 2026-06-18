# Gmail AI Cleanup

Personal Google Apps Script automation that works through an accumulated Gmail unread backlog. It sends five threads per request to Gemini, applies conservative Gmail labels and actions, and writes an audit trail to Google Sheets.

## Current production behavior

- Model: `gemini-2.5-flash-lite`
- Search: `is:unread older_than:30d -label:AI/Processed`
- Batch size: five Gmail threads per Gemini request
- Schedule: every five minutes
- Gemini quota response: stop retrying on HTTP 429 and pause for 60 minutes
- Email content limit: 3,000 characters per thread input
- Auto-read threshold: `0.9`

Classification actions:

| Classification | Gmail action |
| --- | --- |
| `MARK_READ` at or above the threshold | Add `AI/Auto-Read`, mark the thread read, archive it, then add `AI/Processed` |
| `MARK_READ` below the threshold | Add `AI/Needs-Review`, keep unread, archive, then add `AI/Processed` |
| `KEEP_UNREAD_ARCHIVE` | Add `AI/Needs-Review`, keep unread, archive, then add `AI/Processed` |
| `DO_NOT_TOUCH` | Add `AI/Protected`, keep unread and in Inbox, then add `AI/Processed` |
| API, parsing, or Gmail error | Record the error without treating the thread as successfully processed |

Each continuous run also creates an `AI/Continuous-<timestamp>` campaign label. `AI/Processed` is the idempotency marker that prevents a successfully handled unread thread from being selected again.

## Repository layout

```text
src/
  appsscript.json   Apps Script manifest
  Code.gs           Production Apps Script source
```

Runtime credentials and state are not stored in Git.

## Required Script Properties

Configure these in **Apps Script → Project Settings → Script Properties**:

| Property | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Gemini Developer API authentication |
| `AUDIT_SPREADSHEET_ID` | Created automatically by `setupAuditSpreadsheet()` |

The script also maintains `CONTINUOUS_*` and legacy `PRODUCTION_*` properties for job state. Do not copy those values into source control.

## Initial setup

In the Apps Script editor:

1. Add `src/Code.gs` and `src/appsscript.json` to the project.
2. Set `GEMINI_API_KEY` in Script Properties.
3. Run `setupAuditSpreadsheet()` once and open the logged spreadsheet URL.
4. Run `setupProductionLabels()` once.
5. Run `testGeminiClassification()` and `runDryBatch()` before production.
6. Run `startContinuousCleanup()` once to create the five-minute trigger.

Apps Script requests authorization the first time Gmail, Sheets, external HTTP, and triggers are used.

## Operations

Run these functions manually from the Apps Script editor when needed:

| Function | Purpose |
| --- | --- |
| `getContinuousCleanupStatus()` | Show active state, processed count, campaign, and quota pause |
| `runContinuousBatch()` | Run one five-thread production batch immediately |
| `stopContinuousCleanup()` | Disable continuous mode and delete its trigger |
| `startContinuousCleanup()` | Start a new campaign and create one continuous trigger |
| `runDryBatch()` | Classify a batch without changing Gmail |

Before deploying a material prompt, threshold, query, or action-policy change:

1. Run `stopContinuousCleanup()` in production.
2. Test the new version with `runDryBatch()`.
3. Deploy or paste the reviewed `Code.gs`.
4. Run `startContinuousCleanup()` once.
5. Check the Apps Script Triggers page and confirm that only one `runContinuousBatch` trigger exists.

## Safety and privacy

- Never commit `GEMINI_API_KEY`, OAuth credentials, tokens, webhook secrets, or exported Script Properties.
- The API key is read only from `PropertiesService` and sent in the `x-goog-api-key` request header.
- Email bodies are truncated before being sent to Gemini, but sender, subject, date, and body excerpts still leave Gmail and are processed by the configured Gemini API tier.
- Review `AI/Auto-Read` and the audit spreadsheet regularly, especially after policy changes.
- Keep the repository private unless the code and Git history have been reviewed for personal identifiers and secrets.

## Optional clasp synchronization

The repository can be synchronized with Google Apps Script using [`clasp`](https://github.com/google/clasp). `.clasp.json` is intentionally ignored because it contains project-specific configuration.

Install and authenticate:

```bash
npm install -g @google/clasp
clasp login
```

When enabling `clasp`, verify `rootDir` is `src` and run `clasp status` before either `clasp pull` or `clasp push`; these commands can overwrite the local or remote Apps Script source.
