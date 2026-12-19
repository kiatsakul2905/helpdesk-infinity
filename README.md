# Helpdesk Infinity

เกมแก้ปัญหาผู้ใช้แนว IT บนเว็บ 100,000 เคส 6 สายงาน (IT Support, Programmer, Cybersecurity, Tester, Data Center/Server, Data Analysis) มีปรนัย ข้อเขียน โหมด Infinity หน้าสเตตัส และตอบด้วยเสียง

- `index.html` – ตัวเกม
- `cases.js` – คลังโจทย์

เว็บไฟล์ static ล้วน ไม่ต้อง build ทุก push เข้า `main` จะ deploy ขึ้น Vercel อัตโนมัติ

## ล็อกอิน (เวอร์ชัน Vercel)

- ล็อกอินด้วย Google ผ่าน Neon Auth (โปรเจกต์ Neon `helpdesk-infinity`)
- สถิติเก็บในตาราง `stats` และอันดับในตาราง `scores` (มี Row-Level Security: แก้ได้เฉพาะของตัวเอง ทุกคนอ่านอันดับได้)
- `vendor/neon-sdk.js` คือ `@neon/neon-js` 0.10.3 ที่ bundle ไว้ใช้ในเบราว์เซอร์
