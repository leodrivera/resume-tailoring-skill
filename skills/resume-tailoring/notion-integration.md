---
name: notion-integration
schema_version: 1
description: Notion MCP save protocol. Invoked at Phase 4.6 after PDF output. Always attempted; gracefully degrades if MCP unavailable.
---

# Notion Integration Protocol

Always attempted after PDF generation. Gracefully degrades if Notion MCP is unavailable.

## Tools Used

- `mcp__claude_ai_Notion__notion-search` — discover database by name
- `mcp__claude_ai_Notion__notion-fetch` — fetch database to get data source collection ID; fetch existing page for idempotency check
- `mcp__claude_ai_Notion__notion-create-database` — create database on first run when none exists
- `mcp__claude_ai_Notion__notion-create-pages` — create new page (parent must be `data_source_id`, not `database_id`)
- `mcp__claude_ai_Notion__notion-update-page` — update existing page

## Step 1 — Resolve data_source_id

**1a. Auto-discover via MCP:**
   - Call `notion-search` with `query = "Job Applications"`, no extra filters.
   - Filter results by `type == "database"`.
   - **Exactly one database match:** call `notion-fetch` on that database ID to get its data source collection URL (`collection://{data_source_id}` from `<data-source url="...">` tag). Store both the database ID and the data source ID. Print:
     ```
     🔍 Auto-discovered Notion database "Job Applications" → data_source_id: {data_source_id}
     ```
     Proceed to Step 2.
   - **Zero matches:** offer auto-create at workspace level.
     ```
     ⚠️  No Notion database "Job Applications" found.

     Create one now at workspace level? (Y/n)
     ```
     - **User declines (n):** skip Notion save with: `Skipping. Create a "Job Applications" database in Notion and re-run to enable logging.`
     - **User accepts (Y or empty):** call `notion-create-database`:
       - `title`: `"Job Applications"`
       - `parent`: **omit entirely** → MCP creates at workspace root.
       - `schema` (SQL DDL — column names double-quoted, type options single-quoted):
         ```sql
         CREATE TABLE (
           "Company" TITLE,
           "Role" RICH_TEXT,
           "Application Date" DATE,
           "Coverage %" NUMBER,
           "Notes" RICH_TEXT,
           "Resume URL" URL,
           "Idempotency Key" RICH_TEXT,
           "Response" SELECT('pending':gray, 'interview':blue, 'rejected':red, 'offer':green)
         )
         ```
       - **On success:** parse `<data-source url="collection://{data_source_id}">` from response. Store `data_source_id`. Print:
         ```
         ✅  Created Notion database "Job Applications" at workspace root → data_source_id: {data_source_id}
         ```
         Proceed to Step 2.
       - **On create failure:** warn + skip per Step 6.
   - **Multiple database matches:** warn and skip with list:
     ```
     ⚠️  Multiple Notion databases match "Job Applications":
           - {db1_id}: {db1_title}
           - {db2_id}: {db2_title}
         Skipping save — too ambiguous. Rename one database and re-run.
     ```
   - **MCP search fails:** treat as MCP unavailable (Step 6).

Never block generation for any branch above.

## Step 2 — Compute idempotency key

**With job ID (preferred):** `${company_slug}__${job_id}__${%Y-%m-%d}`
**Without job ID (fallback):** `${company_slug}__${role_slug}__${%Y-%m-%d}`

Use the posting company slug (e.g. `agile-engine`), not the client company, so keys are stable regardless of whether client name is known.

Examples:
- `agile-engine__id50062__2026-05-15`
- `verve__data-engineer__2026-05-04`

## Step 3 — Check for existing page

`notion-search` is semantic and cannot reliably match exact field values. Use this fallback strategy:

1. Call `notion-search` with `query = {company_name}` (use client company name if provided; else posting company name), `data_source_url = "collection://{data_source_id}"`.
2. For each result returned: call `notion-fetch` on the page ID and check the `Idempotency Key` property value.
3. If a page's `Idempotency Key` matches → update that page (Step 5).
4. If no match after scanning all results (or zero results) → create new page (Step 4).

Accept that duplicate detection is best-effort. Creating a duplicate is preferable to blocking.

## Step 4 — Create page

Call `notion-create-pages` with `parent.type = "data_source_id"` and `parent.data_source_id = {data_source_id}` (the collection ID from Step 1 — NOT the database ID). Properties:

| Field | Notion property | Notion type | Value |
|-------|----------------|-------------|-------|
| application date | `Application Date` | date | today (ISO 8601) |
| company | `Company` | title | client company name if provided; else posting company name |
| role | `Role` | rich_text | job title from JD |
| coverage % | `Coverage %` | number | integer 0–100 |
| notes | `Notes` | rich_text | `Via {posting_company} · {job_id} · ` + top gaps summary (≤200 chars total) when client differs from posting company; else top gaps only |
| resume path | `Resume URL` | url | absolute path to generated .docx |
| response | `Response` | select | `pending` |

Always include `Idempotency Key` (rich_text) regardless of other fields.

**Page body — Job Description:** After setting properties, add the full JD text as page body content. Use a heading block (`"Job Description"`) followed by paragraph blocks containing the JD verbatim. Split into ≤2000-char chunks if needed — Notion block limit per request. If the JD was fetched from a URL rather than pasted inline, include the source URL as the first line before the JD text.

If a property doesn't exist on the target DB: skip silently, log `Notion: skipped missing property "{name}"`. Required minimum: `Company`, `Idempotency Key`. If either missing → fall through to Step 6 schema-mismatch warning.

## Step 5 — Update existing page

Call `notion-update-page` with same property values as Step 4. Overwrites all mapped fields. Re-append the JD body blocks only if the page body is empty (to avoid duplicating content on retry).

## Step 6 — Graceful degradation

**MCP unavailable / auth expired:**
```
⚠️  Notion MCP unavailable. Resume generation is complete — application was NOT saved to Notion.

To save to Notion:
1. Fix the MCP connection (re-authenticate via /mcp or check Notion integration settings).
2. Reply "retry Notion" and I'll run the save step again without regenerating the resume.
```
Wait for user reply. If user says "retry Notion" (or equivalent): re-run from Step 1. Otherwise: proceed.

Never block resume generation for Notion failure.

**Network / rate limit:** Retry up to 3 times with 2s / 4s / 8s backoff. If all fail: log same warning as MCP unavailable and wait for user reply.

**Schema mismatch (property not found in DB):**
```
⚠️  Notion property "{prop}" not found in database.
Required: Application Date (date), Company (title), Role (rich_text), Coverage % (number), Notes (rich_text), Idempotency Key (rich_text).
```

## Step 7 — Confirm

On success:
```
✅  Saved to Notion: {company} — {role} ({coverage_pct}% coverage)
```
