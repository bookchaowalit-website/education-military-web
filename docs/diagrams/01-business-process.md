# 01 — Business process (As-Is / To-Be)

education-military-web คือหน้าเว็บฝั่ง browser ล้วน (military.bookchaowalit.com) แสดงบันทึกรูปแบบยุทธศาสตร์สมมติ 6 รายการ ให้ผู้เยี่ยมชมค้นหาและกรองตามยุค ไม่มี API, ไม่เก็บคำค้นหรือสถานะตัวกรอง (ยกเว้นรายงานข้อผิดพลาดไป Sentry เมื่อกำหนด `NEXT_PUBLIC_SENTRY_DSN` ทั้งฝั่ง browser และ server)

Last reviewed: 2026-11-28 · commit `ea82f90`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  PUSH["push or PR to main"] --> CI["GitHub Actions: shared ci-node (lint, typecheck, vitest coverage 90, build) + shared security scan"]
  MAIN["push to main"] -.->|"PRODUCT.md, 2026-10-23: no Git link, CLI deploy only [ต้องยืนยัน]"| PROD["production build: may lag main until a manual Vercel CLI deploy"]
  CODE["code on main (components/records-view.tsx)"] --> PAGE["GET / : RecordsView, era = all, empty query"]
  PAGE --> LIST["filterRecords over 6 records in lib/military.ts"]
  LIST --> TYPE["visitor types in search (title, theatre, tags only)"]
  LIST --> ERA["visitor picks an era chip (counts follow the search)"]
  TYPE --> LIST
  ERA --> LIST
  LIST --> ANY{"any record matches?"}
  ANY -->|yes| CARDS["every shown record renders with objective, constraint, lesson in place"]
  ANY -->|no| EMPTY["empty state: Show all records clears query and era, focus back to search"]
  EMPTY --> LIST
  PAGE -.->|"runtime error, only if NEXT_PUBLIC_SENTRY_DSN set"| SENTRY["Sentry, errors only, scrubEvent strips request, user, query strings"]
  DIRECT["separate request: GET /more-projects (old URL)"] --> REDIR["308 to bookchaowalit.com"]
```

Sources: `app/page.tsx`, `components/records-view.tsx`, `lib/military.ts`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `PRODUCT.md`

ผังแยกพฤติกรรมของโค้ดบน `main` (ล่าง) ออกจากสถานะ production: `RecordsView` เข้า `main` เมื่อ 2026-11-19 (commit `f945d4b`) ถ้า production ยังเป็น build เดิม ผู้ใช้จะเห็นการเปิดทีละรายการแทน [ต้องยืนยัน]. ปุ่ม More projects ใน footer ลิงก์ตรงไป bookchaowalit.com ไม่ผ่าน `/more-projects`.

ข้อเท็จจริงจากโค้ด: `components/records-view.tsx` ไม่เรียก `pickSelected` และไม่มีการเลือกเปิดบันทึกทีละรายการ (ทุกรายการที่ผ่านตัวกรองแสดงรายละเอียดครบ) ต่างจาก README และ PRODUCT.md ที่เขียนว่าเลือกเปิดทีละรายการ. PRODUCT.md ว่าไม่มี analytics นอกจาก Vercel Analytics แต่ไม่พบ `@vercel/analytics` ใน `package.json` หรือ `app/` [ต้องยืนยัน] ว่าเปิดที่ระดับ Vercel project หรือไม่. สถานะ deploy จริงของ production [ต้องยืนยัน] (PRODUCT.md บันทึกเมื่อ 2026-10-23).

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart TD
  PUSH["push to main"] --> CI["GitHub Actions: shared ci-node + shared security scan"]
  PUSH --> VERCEL["Vercel Git deploy to military.bookchaowalit.com"]
  VERCEL --> PAGE["GET / : RecordsView (same page as As-Is)"]
```

Sources: `PRODUCT.md` (owner action D9: connect Vercel Git to this repository)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel project ไม่มี Git link, deploy ด้วย CLI เท่านั้น → push to `main` deploy เอง | decide | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9) |
| G2 | README/PRODUCT.md บอกว่าเลือกเปิดบันทึกทีละรายการ แต่โค้ดแสดงทุกรายการพร้อมรายละเอียด → แก้เอกสารให้ตรงโค้ด (หรือ owner ตัดสินให้คืนพฤติกรรมเลือกเปิด) | todo | claude | `components/records-view.tsx`; `lib/military.ts` `pickSelected` ไม่ถูกเรียกจากหน้า |
| G3 | PRODUCT.md อ้าง Vercel Analytics แต่ไม่พบในโค้ด → ตรวจแล้วแก้เอกสารหรือยืนยันที่ Vercel | todo | claude | `package.json`, `app/layout.tsx` (ไม่มี import) |

## Open questions

- production ตาม `main` อยู่หรือไม่ (PRODUCT.md บันทึกว่า deploy ล่าสุด 2026-10-08)
