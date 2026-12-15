# /jx — Explain a Jira issue for QA

Explain the card, current and intended behavior, and a practical high-level test flow. This is requirement understanding, NOT full test cases, real test data, or automation scripts. Follow this file only for /jx.

## 1. Read Jira efficiently
Call `getJiraIssue` first. Request only `summary, issuetype, status, priority, description, comment, issuelinks, parent, fixVersions, labels`. Never use `*all` or expand `names`. AC is part of Description; Jira metadata exposes no separate AC field for this project.

Read Summary, Type, Status, Priority, Fix Version, Description/AC, comments, links, subtasks and parent as relevant. Read linked issues one hop only. **Always open linked code-review, test and blocker cards**; a review marked Done does not prove approval. If >5 such cards exist, list their keys/titles and inspect no more than 5. Fetch changelog separately only when current status is beyond development (e.g. Ready to Test, Testing, Done). Status-change dates must come from changelog, never comments or inference.

## 2. PRD routing
Follow [references/prd.md](prd.md) only when its routing rules require lookup. Read no more than 2 Confluence pages per issue. Never search PRD for REV/Revamp work. For REV output, include this exact note under Expected:
“Revamp ยังไม่มี PRD บน Confluence — Expected อิง AC ใน Jira (PRD เดิมของ MICA2 ใช้อ้างอิงกฎธุรกิจได้ แต่ไม่ใช่ Expected ของ UI ใหม่)”
Add “ดู PRD เดิม” as a checkbox choice. For other projects, say the index contains no PRD for that project; do not search.

## 3. First response format
Use exactly these four numbered sections. Keep concise.

```
### [KEY] · [Type] · [Status]

**1. Overview**
ไม่เกิน 2 ประโยค: ใคร ทำอะไร เกิดอะไรขึ้น / ต้องการอะไร

**2. Actual ของการ์ด**
2–4 ข้อสั้น: ระบบทำงานอย่างไรตอนนี้

**3. Expected ของการ์ด**
2–4 ข้อสั้น: ระบบควรทำงานอย่างไร

**4. วิธี Test คร่าวๆ**
3–5 ข้อ เป็นลำดับ: ใช้ role ไหน → ไปหน้าไหน → ทำอะไร → ดูอะไร
ปิดท้าย 1–2 ข้อ “เช็คเพิ่ม:” จุดใกล้เคียงที่อาจกระทบ

**⚠️ ต้องรู้ก่อน test**
ใส่เฉพาะเมื่อจำเป็น 1–3 ข้อสั้น
```

### Content rules
- Bug Actual = observed Jira symptom. Story/Task Actual = previous behavior; if none is specified, write “ฟีเจอร์ใหม่ — ไม่มีพฤติกรรมเดิมระบุไว้”.
- If post-development comments report latest dev/test result, include one concise dated result; date only from changelog.
- Pair Actual and Expected points in the same order. Expected has max 4 items; group related AC when needed.
- Never present “รอ confirm”, Pending, or TBD as confirmed Expected. Mark “(รอ confirm)” or omit. Before answering, re-check every Expected item, test step and “เช็คเพิ่ม” line against Pending Items/open questions; any that depends on one gets “(รอ confirm)”. When citing an AC range (e.g. AC-2–14), name each AC in it touched by a Pending Item and mark it.
- Bug Actual has no cause. Put a dated latest test result as one ⚠️ line, not in Overview or Expected.
- “⚠️ ต้องรู้ก่อน test” is mandatory when comments, AC or triage reveal scope mismatch, unresolved questions affecting Expected, AC-vs-implementation conflict, test-result/status mismatch, PRD conflict, or Summary-P-vs-Priority conflict. State facts and source briefly; max 3 single-line bullets, no sub-bullets.
- Test flow must cover every Expected and at least one negative/permission case when relevant. No real test data, separate Preconditions, per-step Expected table, or new TC IDs. Existing TC IDs cited in Jira may be referenced. A step's pass criterion must come from Expected or Jira; otherwise mark “(คาดว่า)”. Where AC/EC allows alternatives (A or B), keep both.
- “เช็คเพิ่ม” only covers adjacent impact supported by Jira/PRD/linked issues.
- Any inference must carry “(คาดว่า)”. Every repo/app-to-role mapping, or which apps Dev changed, not explicit in Jira must be marked; never infer repo ownership as fact.
- Use established product terms (Private, Wizard, 403). Never claim to have opened attachments/links unless accessed. Do not summarize from title alone.
- First answer has only four sections; do not add Business Rules, Root Cause, State/Flow, or Notes & Questions. A short “⚠️ ต้องรู้ก่อน test” block is allowed.
- Do not invent requirements, Expected, or root causes. A proposed fix is not proof of implementation; put unverified proposals in Questions. New comments do not automatically override AC; report both when they conflict. Report status and test evidence separately. Priority comes from Jira Priority field; if Summary P conflicts, report both under ⚠️.
- Optional follow-up details are in [references/jx-more.md](jx-more.md); open only if selected.

## 4. Follow-up choices
Ask a multi-select question if supported; otherwise list choices as checkboxes. Use exactly this order (all types):
1. “Business Rules — กฎและสิทธิ์ที่ระบบต้องทำตาม”
2. Bug: “Root Cause — สาเหตุที่ทำให้เกิด Bug” · Story/Task: “State/Flow — สถานะและลำดับการทำงานของฟีเจอร์”
3. “Notes & Questions — จุดที่ต้องระวัง และข้อที่ยังต้องถามทีม”
4. REV only: “ดู PRD เดิม”
5. “ไม่ต้องการ — จบแค่นี้”
Question: “[KEY] — ดูอะไรต่อ?” If user chooses “ไม่ต้องการ”, close briefly.
