# CIG Web Hub — cigblu.com

ที่เดียวสำหรับ **IT · MKT · Eng/QA · Sales** — แต่ละหน้าเว็บ cigblu.com บอกว่า
**ต้องทำอะไร · ใช้ไฟล์ไหน · ใครทำ · เสร็จเมื่อไร** และ Dashboard บอกว่าพร้อมเปิดตัวหรือยัง

## เปิดใช้งาน
- `index.html` = Dashboard: กระดาน go-live แยก 3 คอลัมน์ (IT / MKT / อื่นๆ) + สถานะทุกหน้า + การอนุมัติ 4 ฝ่าย · คอลัมน์มาจาก `st` ของงาน (คนที่ต้องลงมือคนถัดไป)
- `todo/` = งานทั้งหมด แยก ก่อน go-live / หลัง go-live และกรองตามฝ่ายได้ (`todo/index.html#IT`, `#MKT`, `#other`)
- `url-map/` = URL ที่ตกลงแล้ว + redirect จากเว็บทดสอบและเว็บเก่า
- `site-wide/` = งานที่ไม่ใช่ของหน้าใดหน้าหนึ่ง (โดเมน, server, อีเมล, ทดสอบ, อนุมัติ)
- `navigation/` = แถวที่ 2 ใน Dashboard: งานเมนู + mapping, หน้าตา, ค่าตั้งที่วางแทนได้, footer, breadcrumb (งานใน pages.json, เนื้อหาอธิบายใน `_src/cigblu/docs/navigation.html` — ไฟล์ใน `docs/<id>.html` ต่อท้ายหน้านั้นอัตโนมัติ)
- `guide-it/` = คู่มือ IT ทดสอบความเร็ว / มือถือ / accessibility / SEO + AI crawler (เนื้อหาใน `_src/cigblu/docs/guide-it.html`)
- โฟลเดอร์หน้า = URL ที่ตกลง (เช่น `products/refrigeration/unit-cooler-slim-type/`) ไม่ใช่ URL เว็บทดสอบตอนนี้
  โฟลเดอร์ชื่อเก่า (เช่น `products/special-coating/`) เหลือไว้เป็นหน้า redirect ให้ลิงก์ที่ส่งไปแล้วยังใช้ได้

## วิธีแก้ข้อมูล
หน้า `index.html` ทุกหน้าในโฟลเดอร์นี้ **สร้างจากสคริปต์** — อย่าแก้ HTML ตรงๆ

1. แก้ `../_src/cigblu/pages.json` (หรือ `redirects-old-site.json`)
2. รัน `python3 _src/cigblu/build.py` จาก root ของ repo
3. commit ทั้ง `_src/` และ `cigblu/`

สคริปต์เขียนเฉพาะ `index.html` — ไฟล์อื่นในโฟลเดอร์หน้า (รูป, draft, PDF) ไม่ถูกแตะ

## มาตรฐานการเขียน 1 งาน (1 การ์ด)
| ช่อง | เขียนอะไร |
|---|---|
| `p` | `P0` ด่วน — ต้องแก้ก่อน go-live (เสียหายถ้าคนเห็น / รับ lead ไม่ได้) · `P1` ต้องเสร็จก่อน go-live · `P2` หลัง go-live — **งาน go-live ของรอบนี้ = P0 + P1** |
| `short` | (เฉพาะ P0/P1) ชื่อสั้นที่แสดงบนกระดาน go-live ใน Dashboard |
| `final` | `true` = ทำวันสุดท้าย หลังงานอื่นเสร็จ (อนุมัติ 4 ฝ่าย, ย้ายโดเมน) |
| `who` | ใครลงมือ: IT / MKT / Sales / Eng/QA / Ti (ใช้ `A → B` เมื่อ A ส่งต่อให้ B) |
| `t` | ปัญหาที่เห็นบนเว็บ — ภาษาไทยง่ายๆ ใส่ข้อความ/URL จริงที่เจอ |
| `do` | ทำอะไรให้เสร็จ แบบที่ทำตามได้เลย (ชื่อไฟล์, URL, ข้อความใหม่) |
| `files` | ไฟล์ที่ต้องใช้ — ไฟล์ที่จะขึ้นเว็บอยู่แล้ว (รูป, og, favicon) เก็บใน hub ให้โหลดได้โดยไม่ต้อง login · เอกสารภายใน/ร่าง อยู่ใน repo private (`kind: private`, แสดง 🔒) |
| `done` | เสร็จเมื่อเห็นอะไรบนเว็บจริง (ตรวจได้) |
| `st` | `wip-it` (IT กำลังทำ) / `it` / `mkt` / `sales` / `eng` / `test` / `decide:<ใคร>` / `done` — "เสร็จ" ใช้เมื่อเช็คบนเว็บจริงแล้วเท่านั้น ไม่ใช่แค่เตรียมไฟล์เสร็จ |

ภาษา: อธิบายเป็นภาษาไทย · ชื่อไฟล์, URL, โค้ด, ข้อความปุ่ม เขียนเป็นภาษาอังกฤษตามที่อยู่บนเว็บ
หน้าที่ URL ตอนนี้ ≠ URL ที่ตกลง สคริปต์เพิ่มการ์ด "เปลี่ยน URL" ให้เอง (ใส่ `dupes` ถ้ามีหน้าซ้ำ)

## Sync log
- 2026-12-08 (รอบ 2): ตั้งเป้ารอบนี้ = go-live www.cigblu.com · Dashboard เปลี่ยนเป็นกระดาน go-live แยก IT / MKT / อื่นๆ · go-live = P0 + P1 (21 งาน: IT 12, MKT 3, อื่นๆ 6) · ย้ายขึ้น P1: GA4, http 301, favicon · ย้ายลง P2: หน้า Tube-in-Tube Condenser, เนื้อหา Engineering (เสนอซ่อนเมนูไว้ก่อน), ฟอนต์ · วัน go-live รอ Ti กำหนด
- 2026-12-08: IT ย้ายเว็บทดสอบไป **webtest.cigblusolutions.com** — เช็คทุกหน้าแล้ว ปิดได้ 60+ ข้อ: URL ใหม่ + redirect 308 ครบ, เมนู/sitemap/llms.txt ใหม่, noindex บน webtest, ซ่อนหน้า template/บทความที่มีโน้ต, เอาโน้ตภายในหน้า Contact และ Careers mockup ออก, มีภาษาไทย · P0 เหลือ: เว็บเดิม web.cigblusolutions.com ยังเปิด index, ฟอร์ม Contact รอทดสอบส่งจริง, Privacy Policy, การอนุมัติ 4 ฝ่าย · งานใหม่: canonical 3 หน้าชี้ URL เก่า, breadcrumb แสดง `&nbsp;` 35 หน้า, ภาษาไทยไม่มี URL แยก/hreflang
- 2026-10-27 (รอบ 2): Ti ยืนยัน claim ทั้งหมด (คงไว้) · 30,000 sq.m = พื้นที่รวม (เอา Pathumthani ออก) · ฟอร์ม CTA IT กำลังทำ · เพิ่มหน้าเมนูเว็บ + คู่มือ IT · ร่างข้อความปุ่มให้ MKT · ระบุวิธีแก้อีเมลใน footer
- 2026-10-27: เช็คเว็บจริงทุกหน้า (web.cigblusolutions.com — เว็บทดสอบเดิม) + รวมรายงานทบทวนเว็บ 26 ต.ค. 2569 — IT ขึ้นครบเกือบทุกหน้าแล้ว
  ยังไม่พร้อมเปิดตัว (P0 ค้าง 13 ข้อ) · Ti อนุมัติ URL ใหม่ (`/products/<family>/<รุ่น>`), ระดับ P0/P1/P2, เก็บไฟล์ public ใน hub, ภาษาไทยง่าย
  สร้าง hub ใหม่ทั้งชุดจาก `_src/cigblu/` · ลบ prototype mirror ที่ล้าสมัย (contact, careers, 404, marine) เพราะหน้าจริงขึ้นแล้ว
- 2026-09-16: เพิ่ม 27 model pages + 4 solution pages จาก `cib-website`

> เว็บภายใน — ตั้ง `noindex` ทุกหน้า · repo นี้เป็น public: อย่าใส่รายงานภายใน, ร่างที่ยังไม่อนุมัติ หรือข้อมูลส่วนตัว
