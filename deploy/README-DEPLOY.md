# Deploy BuddyBook v1.1 (Exam Practice Phase 1) → Cloudflare

## What's new in this build
- ✏️ **ฝึกทำโจทย์** (Exam Practice) — การ์ดใหม่ใน Quick Menu (span 3 cols)
- 📖 **Practice mode** — ทำ 1 ข้อ → ดูเฉลย + XP → ข้อถัดไป
- ⏱️ **Test mode** — จับเวลา 1 นาที/ข้อ + navigator ข้อ 1-N + สลับข้อได้
- 🎯 **Review mode** — ดูข้อ+เฉลยทั้งหมด (highlight ข้อผิด)
- 🎉 **Result screen** — donut chart, สถิติ, ข้อผิด, ปุ่ม Share LINE (เลือกรวมข้อผิดได้)
- ✏️ **Create Quiz** — สร้างชุด + พิมพ์ข้อสอบ MCQ (คำถาม, 4 ตัวเลือก, เฉลย, คำอธิบาย)
- 💾 เก็บใน localStorage (แยกตาม profile)

## Deploy steps (PC + Codespaces)
1. อัปโหลด zip → Codespace
2. `unzip -o *.zip -d deploy && cd deploy`
3. `export CLOUDFLARE_API_TOKEN=<token>` (ใช้ token เก่าถ้ายัง active หรือสร้างใหม่)
4. `npx wrangler deploy`

SW cache ยังเป็น buddybook-v3 → force refresh ในเบราว์เซอร์ (Ctrl+Shift+R) หลัง deploy
