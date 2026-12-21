# Notion Completed-Request Notifications (Make.com)

A no-code, cross-platform workflow that watches for updates in a Notion requests database, notifies a Slack channel when a request reaches **Done**, and logs notified requests to Google Sheets.

**Stack:** Make.com · Notion · Google Sheets · Slack

## Problem
Teams tracking requests in Notion can miss completed work or send duplicate completion announcements. This workflow connects request status changes with team updates and a lightweight notification log.

## Workflow

```text
Notion: Watch updated requests
  └─ Filter: Status = Done
       └─ Google Sheets: Search Automation Log by request Title
            └─ Filter: Number of matching rows = 0
                 └─ Slack: Post completion message
                      └─ Google Sheets: Append notification log row
```

### Module details
1. **Watch Requests (Notion):** watches updates to a configured database; the exported scenario's per-cycle limit is 2.
2. **Status filter:** only passes records whose Notion `Status.name` equals `Done`.
3. **Duplicate Check (Sheets):** searches column A (Title) and returns up to one matching row.
4. **Row-does-not-exist filter:** proceeds only when the search module reports zero matches.
5. **Slack Notification:** posts a completion message with title, owner, and an updated-at field, using fallbacks for missing title and owner.
6. **Log Entry (Sheets):** appends Title, Owner, Status and Timestamp to an `Automation Log` tab after the Slack step.

## Configuration

The accompanying [sanitized blueprint](./blueprint.json) replaces private Notion, Google Sheets, Slack and Make.com connection identifiers with placeholders. It is a **portfolio reference blueprint**, not a ready-to-run configuration; after importing it into Make.com, reconnect all three apps, select your own Notion database, spreadsheet/tab, Slack channel, and revalidate mappings and filters.

Prepare an `Automation Log` sheet with **Title**, **Owner**, **Status**, **Timestamp** headers in columns A–D. Configure a Notion request database with a status field and the title/owner/date properties appropriate to your setup. Verify the title property mapping: the exported workflow references `properties_value.Title`, whereas some Notion databases expose the title as `Name`. The date expression references `Updated at`, which must exist or be remapped.

## Verification checklist

- Request not marked `Done`: no message or log row.
- New completed request not present in the log: message posted and row appended.
- Completed request whose title already exists in log: no repeat notification.
- Blank title or owner: fallback values appear in the message; check lookup behavior for blank titles.
- Slack/API failure: inspect Make.com execution history; do not assume the request was logged.

## Current implementation limitations

- **Title-based deduplication:** different requests with the same title can be mistaken for duplicates, and renaming a completed request can bypass the existing check. Prefer a stable **Notion page ID** as the key in a production implementation.
- **Not atomic:** Slack posting and logging are separate operations. A failed log write after a successful Slack post can lead to repeat notifications on retry.
- **Concurrent processing:** no transactional lock or guaranteed idempotency under concurrent executions.
- **Configuration-dependent:** the original export contains property-specific mappings that must be checked against the destination Notion schema.
- No measured time savings, delivery rate, or production scale is claimed for this portfolio example.

## Security

The public blueprint intentionally excludes original workspace/resource IDs, connection account labels and connected-account metadata. Do **not** commit raw Make.com exports, credentials, customer records, webhooks, or private Slack/workspace identifiers. Reconnect apps within Make.com after import.

## Files

- [`blueprint.json`](./blueprint.json) — redacted Make.com scenario configuration.
- `README.md` — architecture, setup, verification, limitations and security notes.
