# PRD lookup rules for /jx

The Confluence index is page `3693379606` (Product Requirement Documents). It contains PRDs only for projects **MICA2** and **OLS**.

1. If the issue's Epic project is MICA2 or OLS, use the index and find the matching Epic PRD. Resolve Epic from Parent (or Parent's Parent for a subtask). Search with CQL under ancestor `3693379606`, matching the Epic key in title. If Parent is a generic regression Epic, search an English Summary keyword. Select the most relevant page from excerpts; do not read every continuation.
2. Read at most 2 Confluence pages per issue. Cite `[PRD <key> §<section>]`. Use PRD for Expected and Business Rules. If no match or uncertain, say no related PRD was found and mark unsupported Expected “(คาดว่า)”.
3. If Confluence errors or access is denied, continue from Jira only and add under Expected: “ค้น PRD ไม่ได้ (ไม่มีสิทธิ์/error) — Expected อิง Jira อย่างเดียว”.
4. If PRD conflicts with Jira, report both under Notes & Questions; do not decide which is authoritative.
5. If project is REV (MICA Revamp/redesign), do not search Confluence. Use the exact Revamp note in references/jx.md. Old MICA2 PRDs may inform business rules only, never Expected for the new UI.
6. For every other project, skip lookup and state that the index contains no PRD for that project.
