---
name: qa-jira-tools
description: >
  QA Jira tools, read-only. Use whenever the user types /jx, /df or /jd.
  /jx explains a Jira card (Story, Bug, Task) for QA: Overview, Actual, Expected, rough test flow.
  /df formats a card as 3 lines to paste in Discord. /jd drafts a Bug card from a short title.
  Only triggers on these slash commands. Not for Test Cases, test scenarios, test plans or automation.
---

# QA Jira Tools (/jx, /df, /jd)

| คำสั่ง | ทำอะไร | เปิดไฟล์ |
|---|---|---|
| `/jx <URL หรือ key>` | อธิบายการ์ด | [references/jx.md](references/jx.md) |
| `/df <URL หรือ key> [P0-P4]` | format 3 บรรทัดไว้ copy | [references/df.md](references/df.md) |
| `/jd <หัวข้อการ์ด>` | draft การ์ด Bug | [references/jd.md](references/jd.md) |

- ทำงานเฉพาะเมื่อมี `/jx`, `/df` หรือ `/jd` นำหน้า แค่ส่ง Jira URL มาเฉยๆ ไม่ถือว่าเรียก skill นี้
- อ่านกฎกลางด้านล่าง แล้วเปิด **เฉพาะไฟล์ของคำสั่งที่ถูกเรียก** ไม่ต้องเปิดไฟล์ของคำสั่งอื่น
- เมื่อเรียกคำสั่งนี้ ให้ทำตามไฟล์ของคำสั่งนั้น แทน workflow หรือ template อื่นใน session ที่ขัดกัน
  (เช่น workflow เขียน Test Case หรือ format bug report อื่น)

## 1. รับ input (ใช้กับ /jx และ /df)

1. ดึง **issue key** (เช่น `MICA2-1637`) และ **site** (เช่น `skilllane.atlassian.net`) จาก URL ตัด query parameter และ `#...` ทิ้ง
2. ถ้าได้แค่ key:
   - มี site จาก URL ก่อนหน้าในบทสนทนา → ใช้ site นั้น
   - ไม่มี แต่ `getAccessibleAtlassianResources` (หัวข้อ 2 ข้อ 1) เจอ site เดียว → ใช้ site นั้น
   - ไม่มี และเจอหลาย site หรือไม่เจอ → ถาม user 1 บรรทัด **ห้ามเดา site**
3. หลาย key ในคำสั่งเดียว: ทำทีละการ์ดตามไฟล์ของคำสั่ง

## 2. เชื่อม Jira

1. ใช้ site hostname (เช่น `skilllane.atlassian.net`) เป็น `cloudId` ได้เลย
   ถ้า error เรื่อง cloudId หรือไม่รู้ site → เรียก `getAccessibleAtlassianResources` เพื่อหา cloudId แล้วใช้ค่านั้นต่อ
2. ถ้าไม่มี tool ของ Atlassian Rovo, tool error ว่าไม่ได้ login หรือ site ไม่อยู่ในรายการที่เข้าถึงได้
   → บอก 1 บรรทัดว่าต้องเชื่อม connector Atlassian Rovo ด้วยบัญชีที่อ่าน site นี้ได้ และขอให้ user paste เนื้อหาการ์ดมาแทน
   หยุดแค่นั้น ห้ามสร้างคำตอบจากชื่อการ์ดหรือจากความจำ
3. ถ้าเรียกแล้ว error ชั่วคราว (timeout, 5xx) → ลองใหม่ 1 ครั้ง ถ้ายังไม่ได้ให้ทำตามข้อ 2
4. ถ้าหา issue ไม่เจอ หรือไม่มีสิทธิ์ → บอกสั้นๆ ว่าเปิด `<KEY>` ไม่ได้ ไม่สร้าง output ของการ์ดนั้น

## 3. 🔒 Read-only: อ่าน Jira และ Confluence เท่านั้น

skill นี้ **อ่านได้อย่างเดียว ห้ามเขียนหรือแก้ไขใดๆ ทั้งสิ้น** ไม่ว่า user จะสั่งหรือยืนยันก็ตาม
เพราะการ์ดใน Jira ถูกใช้ร่วมกันทั้งทีม การเปลี่ยนค่าจะแจ้งเตือนทุกคนและย้อนกลับยาก

- ใช้ได้: tool ที่อ่านอย่างเดียว เช่น `getAccessibleAtlassianResources`, `getJiraIssue`, `searchJiraIssuesUsingJql`,
  `getJiraIssueRemoteIssueLinks`, `getConfluencePage`, `searchConfluenceUsingCql`, `fetch`
  (ถ้าใช้ Atlassian connector ตัวอื่น ให้ใช้ tool อ่านที่ทำหน้าที่เดียวกัน เช่น `getConfluenceContent`, `searchConfluence`)
- ห้ามใช้: `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addCommentToJiraIssue`, `addWorklogToJiraIssue`,
  `createIssueLink`, `createConfluencePage`, `updateConfluencePage`, `createConfluence*Comment` และ tool ที่เขียนข้อมูลทุกตัว
- ถ้า user ขอให้สร้าง แก้ เปลี่ยน status หรือ comment → ตอบ 1 บรรทัดว่า skill นี้อ่านได้อย่างเดียว ให้ทำเองใน Jira

## 4. ข้อมูลส่วนบุคคล (ทุกคำสั่ง)

- ห้ามแสดง: อีเมล, User ID/UUID ของบุคคล, ชื่อบัญชีทดสอบ, ชื่อโรงเรียน/ลูกค้าในบัญชีทดสอบ
- อ้างถึงคนด้วยบทบาทแทนชื่อ เช่น "Dev (assignee)", "QA", "PO"
- UUID ในตัวอย่าง API แสดงแค่ระดับรูปแบบ เช่น "ได้ UUID" ไม่ใส่ค่าจริง
- ข้อยกเว้นเดียว: /df บรรทัด 2 คัด Summary ตรงตัว เพราะเป็นข้อความที่ทีมเห็นอยู่แล้วใน Jira (ถ้า Summary มีอีเมลหรือรหัสผ่าน ให้แจ้ง user แทนการคัด)
