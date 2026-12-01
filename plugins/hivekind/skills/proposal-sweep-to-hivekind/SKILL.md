---
name: "proposal-sweep-to-hivekind"
description: "Find proposals sent to prospects in Gmail and Google Drive over the last few days and record them in Hivekind as proposal_sent stages with notes. Use to sweep, log or sync proposals into Hivekind."
---

# Proposal sweep to Hivekind

Find proposals the user's company sent to prospects in the last N days and record them in the user's Hivekind workspace. Hivekind moves account stages forward on its own from replies, meetings, signals and CRM deals, but it cannot see proposals, so this skill fills that gap. Works for any Hivekind user; nothing about the user is hardcoded.

## Settings

Defaults, overridable in the request or the scheduled task prompt (e.g. "lookback 7 days, keywords proposal, SOW, quote"):

- LOOKBACK_DAYS = 3
- KEYWORDS = ["proposal"] (matched case-insensitively in email subjects, PDF attachment names and Drive doc titles)

## Setup

1. Identify the user. Call the Hivekind workspace domain (discover "current user" / "whoami") to get the user's name and email. If that fails, use the email of the connected Google account. Set:
   - OWNER_EMAIL = the user's email
   - INTERNAL_DOMAIN = the domain of OWNER_EMAIL (treat free-mail domains as having no internal domain)
   - TZ = the user's time zone if known, otherwise ask once; in an unattended run, use America/Los_Angeles and say so in the report.
2. Get today's date in TZ and the window start (today minus LOOKBACK_DAYS).
3. Load sources with ToolSearch:
   - Gmail: search_threads, get_thread / get_message, download_gmail_attachment.
   - Google Drive: search_files, get_file_metadata, get_file_permissions, read_file_content.
   - If only one is connected, sweep that one and name the missing connector in the report. If neither is connected, tell the user which connectors to add and stop.
4. Load Hivekind domains: mcp__Hivekind__domain_accounts_v2 (search, notes) and mcp__Hivekind__domain_data_quality_v2 (account updates).
5. Hivekind is V2 domain discovery. For each operation: call the domain with params={action:"discover",query:"<task>"}, then params={action:"describe",operation:"<exact .v2 ID>"} and read its schema, prerequisites and effects, then params={action:"invoke",operation:"<ID>",arguments:{...},operation_id:"<new UUID>"}. Reuse a UUID only to retry the same write. Never guess IDs or pass workspace_id/user_id.
6. Operations you will need: accounts.search.v2, contacts.search.v2, accounts.get.v2 and notes list/create (accounts domain), accounts.update.v2 (data_quality domain).

## Step 1 - Find proposals

Gmail:
- For each keyword K, search: `newer_than:<LOOKBACK_DAYS>d (from:me OR cc:me) (subject:K OR filename:K)`. Keep messages where the subject contains K, or a PDF attachment's file name contains K.
- Keep only messages with at least one recipient outside INTERNAL_DOMAIN (To or Cc). Skip inbound proposals that a vendor sent to the user: the sender must be OWNER_EMAIL or someone @INTERNAL_DOMAIN.
- For each kept message record: sent date, sender, external recipients, subject, PDF name, Gmail thread link, and any Google Docs/Drive links in the body.
- Read the PDF (download_gmail_attachment) or the linked doc for the summary in Step 3. If it cannot be read, use the email body.

Google Drive:
- For each keyword K, search for files whose title contains K, modified within the window.
- For each file, get_file_permissions. External recipients = users or groups whose email is outside INTERNAL_DOMAIN. Domain permissions for another domain count too (use that domain).
- If the only external access is "anyone with the link", there is no recipient to match: check whether a Gmail message in the window links to the doc and use its recipients; otherwise list it as unmatched with reason "link-shared, recipient unknown".
- Record: share or modified date, owner, external recipients, title, doc link. Read the doc for the summary.

Both sources:
- Skip drafts, templates and anything titled or marked "Private - Skip".
- De-duplicate: an email that links a Drive doc and the doc itself are one proposal. Group by recipient domain; keep the earliest sent date and all links.
- If nothing is found, report "No proposals sent in the last <LOOKBACK_DAYS> days" and stop.

## Step 2 - Match to accounts

- For each external recipient domain, call accounts.search.v2 with query=<domain> and match_mode="exact". Exact mode matches the whole name or the whole domain, so a single hit on domain is the match.
- If the domain is a subdomain (e.g. mail.company.com), retry with the registrable domain (company.com).
- If the domain search still finds nothing, fall back to the recipient's email: call contacts.search.v2 with query=<recipient email>. If a contact's email matches exactly, use its account_id and read the account's current stage with accounts.get.v2. Account search can miss accounts that do have the domain set, so do not skip this step.
- Free-mail recipients (gmail, outlook, yahoo, icloud, etc.) cannot be matched by domain: list them as unmatched with the recipient's name and email.
- No hit on domain or contact email = unmatched. Never create accounts. Never match on a fuzzy name; list it as unmatched and mention a possible name match if one is obvious.
- If one proposal went to several external domains, treat each matched account separately.

## Step 3 - Stage and note

Stage order: universe, selected, in_market, engaging, proposal_sent, in_pipeline, customer. parked sits outside the order.

For each matched account:
- Already at proposal_sent, in_pipeline or customer: leave the stage and do not add a note. List under "already at or past proposal_sent".
- parked: leave it alone and flag it in the report (the owner parked it; un-parking is their call).
- universe, selected, in_market or engaging: move it forward.
  - Check notes on the account first. If a note titled "Proposal sent <date>: <title>" for this proposal exists, skip (rerun safety).
  - accounts.update.v2 with account_ids=[id], updates={account_stage:"proposal_sent", stage_reason:"<one line, e.g. Proposal emailed to <recipient> on <date>>"}. A dry run is not needed for stage-only changes. Check the result: if reason is not null (e.g. approval_requested, archived), report it and do not add the note.
  - notes.create.v2 on the account. Title: "Proposal sent <YYYY-MM-DD>: <proposal title or subject>". Body (markdown, short):
    - Date sent; sent by; received by (names and emails)
    - Link to the Gmail thread, PDF name, and/or Drive doc
    - Summary: the options offered and their pricing, terms or term length if stated, and any deadline or expiry. State only what the proposal shows. If pricing is not in the document, say so.
    - Hivekind account link (web_url from the search result)
- Never move a stage backward. Never delete, merge or overwrite existing records. No sends, campaigns or paid enrichment.

## Coverage

This skill only sees mail in the connected user's mailbox and Drive files that user can open. Proposals sent by teammates are missed unless the user is cc'd or the doc is shared with them. Tell the team to cc the founder (the connected user) on every proposal, and say this once in the report when anything looks thin.

## Billing

Report credits spent, using settled_credits_spent from each call's billing where returned, otherwise gateway_credits_spent (they overlap, so do not add both). Routine reads and writes in this skill do not need the user's permission; do not stop to ask. If a describe shows an operation would spend credits beyond a stage change or note, skip it and mention it.

## Style

Plain and direct. No filler, puffery, "moreover/furthermore/additionally/notably", "not X but Y", strained metaphors, or words like "drives"/"carries"/"load bearing". Minimal bold, sentence-case headers, no emoji.

## Report (under 12 lines)

- Sources swept and window (dates); time zone assumed if any
- Accounts moved to proposal_sent: name, previous stage, proposal title, date
- Already at or past proposal_sent (no change): names
- Unmatched proposals: recipient, email domain, title, date, link, so the user can add the account
- Flags: parked accounts, approval requests, link-shared docs with unknown recipients, unreadable PDFs, failed writes
- Credits spent
