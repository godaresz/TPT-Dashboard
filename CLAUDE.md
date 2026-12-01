# CLAUDE.md — TPT-Dashboard ผลวัดความดัน พขร. TPT (ทุกแผนก)

## กฎที่ต้องทำตามเสมอ
- **ทุกหน้าเว็บต้องมี "Made By Suwarot Thanabat L150081"** (ผู้ใช้กำหนด)
  ใน `site/index.html` คือ `<div class="madeby">` **ค้างมุมซ้ายบน (position:fixed) ตลอดแม้เลื่อนหน้า** — ห้ามลบ หน้าใหม่ต้องใส่แบบเดียวกัน
- ตอบผู้ใช้เป็นภาษาไทย
- merge เฉพาะเมื่อผู้ใช้สั่งชัดเจน

## ที่มา
แยกมาจาก repo `godaresz/Dashboard` (Dashboard ความดัน TPT + Forklift) — โค้ดหน้าเว็บเกือบเหมือนกัน ต่างที่:
- จัดกลุ่มตาม **แผนก** (คอลัมน์ Department) แทนชื่อชีต — `GROUP_BY` ใน `scripts/build_data.py`
- "วันล่าสุด" ใช้วันเดียวกันทุกแผนก — `LATEST_PER_GROUP = false` ใน `site/index.html`
- ข้อความ "ประเภท" → "แผนก" · ชื่อไฟล์ส่งออก `BP-TPT_...` · คีย์ localStorage `tpt-*` (อยู่โดเมน godaresz.github.io เดียวกับเว็บเดิม)
- แก้บั๊ก/ฟีเจอร์ในเว็บหนึ่ง ให้พิจารณาทำอีกเว็บด้วย

## โครงสร้าง
- `data/Data TPT.xlsx` ซิงก์จาก `C:\Users\l150081\OneDrive - ISUZU MOTORS LIMITED\Share\Data TPT.xlsx` ด้วย `tools/sync-from-share.ps1`
- `scripts/build_data.py` แปลง Excel → `site/data.json` (GitHub Actions รันตอน deploy · ไม่ commit data.json)
- `site/notes.js` หมายเหตุ **ใช้ร่วมกับเว็บเดิม** (RTDB `bp-dashboard/notes`, คีย์ `TPT|ชื่อ` ผ่าน `noteGroup`) · บัญชีผู้มีสิทธิ์ชุดเดียวกัน (`bp-dashboard/editors`)
- `site/firebase-config.js` โปรเจกต์ Firebase test-stock-78d08 (ใช้ร่วมกับแอป 5ส และ Stock staging — ห้ามแก้ rules ส่วนอื่น) · ตัวนับ online ที่ `bp-dashboard/presence-tpt`
- ต้องใช้ Firebase แพลนฟรี (Spark) — ห้ามใช้ Firebase Storage
- push เข้า `main` = deploy GitHub Pages อัตโนมัติ
