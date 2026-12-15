---
name: qa-jira-tools
description: "Read-only Jira QA helper. Trigger only for /jx, /df, or /jd. /jx explains a Jira issue, /df formats it for Discord, and /jd drafts a Bug in chat."
---

# QA Jira Tools

| Command | Purpose | Read |
|---|---|---|
| `/jx <URL or key>` | Explain a Jira issue | [references/jx.md](references/jx.md) |
| `/df <URL or key> [P0-P4]` | Discord 3-line format | [references/df.md](references/df.md) |
| `/jd <title>` | Draft a Bug in chat | [references/jd.md](references/jd.md) |

- Trigger only when the message starts with `/jx`, `/df`, or `/jd`. A bare Jira URL does not trigger.
- Read this file, then only the reference for the invoked command. Follow it over conflicting session workflows.
- Keep user-facing answers in Thai. Reference files may contain English rules and Thai output labels.

## 1. Input (/jx and /df)
1. Extract issue key and site hostname from URL; strip query and fragment.
2. For a key only: reuse a site URL given earlier; otherwise resolve a single site via `getAccessibleAtlassianResources`. If zero or multiple sites, ask which site. Never guess.
3. Process multiple keys separately.

## 2. Jira connection
1. Use site hostname as `cloudId`; if invalid or unknown, resolve with `getAccessibleAtlassianResources`.
2. If Atlassian Rovo is unavailable, unauthenticated, or lacks site access, ask the user to connect an authorized account and paste the issue. Stop; do not infer from title or memory.
3. Retry transient timeout/5xx once. If still failing, use step 2.
4. If issue is missing or inaccessible, say it cannot be opened; do not produce its output.

## 3. Read-only boundary
Read Jira and Confluence only. Never create, edit, transition, comment, link, or write any Jira/Confluence data, even if requested or confirmed. For write requests, state in one line that this skill is read-only and the user must act in Jira.

## 4. Privacy
Never expose personal email, user ID/UUID, test-account names, or school/customer names from test accounts. Refer to people by role (Dev, QA, PO). Mask UUIDs as “ได้ UUID”. Exception: /df copies Summary exactly, unless it contains an email or password; then warn instead.
