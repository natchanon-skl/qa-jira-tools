# ส่วน B — /df Discord format

ใช้ส่งการ์ดเข้า Discord ของทีมแบบ copy ได้ทันที ทำงานเลยโดยไม่ต้องถามยืนยัน

## B1. ขั้นตอน

1. หา key และ site ตามกฎกลาง "1. รับ input" ใน SKILL.md (ได้แค่ key ต้องได้ site จากกฎนั้น ห้ามเดา เพราะใช้ในบรรทัด 3)
2. อ่าน issue ด้วย `getJiraIssue` โดยขอแค่ `fields: ["summary", "issuetype", "priority"]`
   ต้องได้ Summary, Issue Type, Priority จริง **ห้ามเดา** · ถ้าเปิดไม่ได้ ทำตามกฎกลาง "2. เชื่อม Jira"
3. แปลงค่าตามกฎ B2 แล้วตอบเป็น code block 3 บรรทัด

## B2. กฎการแปลง

**บรรทัด 1: `OPEN [Type] [P]`**
- `OPEN` ใส่เสมอ ไม่ว่า status จริงจะเป็นอะไร (เป็น convention ของทีม)
- Type: `Bug` → `Defect` ส่วน type อื่นใช้ตาม Jira (Story, Task, ...)
- Priority เลือกตามลำดับนี้:
  1. user ระบุมาในคำสั่ง (`/df <URL> P1`) → ใช้ค่านั้น
  2. Summary มี P0–P4 (เช่น `[P2]` หรือ ` P1 `) → ใช้ค่าจาก Summary (convention ของทีมสำหรับ Discord · /jx ยังรายงานตาม field จริง)
  3. ไม่มีทั้งสองแบบ → แปลงจาก Priority field: Highest = P0, High = P1, Medium = P2, Low = P3, Lowest = P4
  4. ถ้า field เป็นชื่ออื่นที่ไม่อยู่ในตารางข้อ 3 → ถาม user ห้ามเดา

**บรรทัด 2:** Summary ตรงตัวตาม Jira ทุกตัวอักษร (ไทย, วงเล็บ, เครื่องหมาย, ช่องว่าง, P ที่อยู่ใน Summary) ห้ามตัดหรือจัดใหม่

**บรรทัด 3:** `https://<site>/browse/<KEY>` ไม่ใช้ markdown link

## B3. Output

ตอบเป็น code block อย่างเดียว ไม่มีคำทักทาย คำอธิบาย หรือ emoji:

```text
OPEN Defect P1
[BUG][EVMS][คาบสอบ]  P1 ชุดข้อสอบส่วนตัวของครูเอง ...
https://skilllane.atlassian.net/browse/MICA2-1637
```

ข้อยกเว้นที่ต้องเขียนเพิ่ม 1 บรรทัดใต้ code block:
- user override P → `P ใน Jira ยังเป็น [ค่าเดิม] (ไม่ได้แก้ใน Jira)`
- P มาจาก Summary แต่ไม่ตรงกับ Priority field → `P ใน Summary = [Px] แต่ Priority field = [ค่า] ([Py])`
- หา issue ไม่เจอ/ไม่มีสิทธิ์ → บอกสั้นๆ ไม่สร้าง output

ห้ามแก้ค่าใน Jira (ดูกฎ Read-only)

หลาย URL ใน `/df` เดียว → ตอบเป็น code block เดียว คั่นแต่ละการ์ดด้วยบรรทัดว่าง
