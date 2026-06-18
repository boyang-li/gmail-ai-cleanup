# Gmail AI Cleanup

Personal Google Apps Script automation for classifying accumulated unread Gmail threads with Gemini, applying conservative Gmail labels, and recording an audit trail.

## Safety

- Keep `GEMINI_API_KEY` in Apps Script **Script Properties**. Never commit it.
- Test changes in dry-run mode before enabling Gmail mutations.
- Treat `AI/Processed` as the idempotency marker.
- Stop the production trigger before deploying material classification-policy changes.

## Repository layout

```text
src/
  appsscript.json   Apps Script manifest
  Code.gs           Production script (added in the next step)
```

The repository can be synchronized with Google Apps Script using [`clasp`](https://github.com/google/clasp), or `Code.gs` can be copied manually from the Apps Script editor.

## Local setup with clasp

```bash
npm install -g @google/clasp
clasp login
clasp clone YOUR_SCRIPT_ID --rootDir src
```

`.clasp.json` is intentionally ignored because it contains project-specific configuration.

