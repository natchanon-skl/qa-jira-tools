# /jx optional detail sections

Open only when the user selects follow-up choices. Show only selected sections, in this order; 2–4 concise points each.

- **Business Rules** — permissions, state conditions, constraints that change feature behavior.
- **Root Cause** — explain plainly, then mention API/field only with Jira evidence. If absent, say “Jira ไม่ได้ระบุสาเหตุ”. Label hypotheses “สาเหตุที่คาดว่าเป็นไปได้”.
- **State/Flow** — states, transitions, or requirement-defined workflow.
- **Notes & Questions** — Notes: constraints, test evidence from comments (environment/date), Fix Version release status. Questions: conflicts/gaps and who should answer (PO/Dev/BA). If none, say “ไม่พบประเด็นที่ต้องยืนยันเพิ่ม”.
- **ดู PRD เดิม** — retrieve a relevant MICA2 PRD only as background business-rule context, never as Expected for new Revamp UI.

A proposed fix is not confirmed implementation without comment/PR evidence. Report conflicting AC and comments side by side. Do not infer root cause.
