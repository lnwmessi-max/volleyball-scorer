# ระบบบันทึกคะแนนและหมุนตำแหน่งวอลเลย์บอล (PWA)
สำหรับ **โรงเรียนราชานุเคราะห์ (สพป.พะเยา เขต 2)** — อ้างอิงกติกา **FIVB Official Volleyball Rules 2025–2028** และปรับแต่งสำหรับกีฬานักเรียน

## ไฟล์ภายในแพ็กเกจ
- `index.html` — ตัวแอปหลัก (HTML/CSS/JS รวมในไฟล์เดียว)
- `manifest.json` — ข้อมูลติดตั้งลงหน้าจอหลัก (PWA)
- `sw.js` — Service Worker สำหรับใช้งานแบบออฟไลน์ข้างสนาม
- `icons/` — ไอคอนแอปขนาด 192, 512, maskable และ Apple Touch Icon
- `assets/PUT_SCHOOL_LOGO_HERE.txt` — คำแนะนำการวางไฟล์ `school-logo.png`

## วิธีนำขึ้นใช้งานออนไลน์ (ฟรีและเสถียรที่สุด)
### วิธีที่ 1: GitHub Pages
1. สร้าง Repository ใหม่บน GitHub (เช่น `volleyball-scorer`)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`index.html`, `manifest.json`, `sw.js`, `icons/`, `assets/`) ขึ้นไปที่ Root ของ Repository
3. ไปที่ **Settings → Pages → Build and deployment** เลือก Branch `main` / `/ (root)` แล้วกด **Save**
4. เปิดลิงก์ `https://<username>.github.io/volleyball-scorer/` บนมือถือผ่าน Chrome (Android) หรือ Safari (iOS)
5. กดเมนู **เพิ่มลงหน้าจอหลัก (Add to Home Screen)** เพื่อใช้งานเต็มจอแบบแอป

### วิธีที่ 2: Cloudflare Pages
1. ลากโฟลเดอร์นี้ทั้งหมดไปวางใน **Cloudflare Pages (Direct Upload)**
2. จะได้ลิงก์ `https://....pages.dev` พร้อมใช้งานทันที

## การใส่ตราโรงเรียนบนใบสรุป A4
- **แบบง่าย:** เปิดแอป → เข้า **ตั้งค่าการแข่งขัน** → กดปุ่ม **อัปโหลดตราโรงเรียน** (ระบบจำไว้ในเครื่องให้อัตโนมัติ)
- **แบบฝังในแพ็กเกจ:** นำไฟล์ตราโรงเรียนเปลี่ยนชื่อเป็น `school-logo.png` วางในโฟลเดอร์ `assets/` แล้วอัปขึ้นโฮสต์พร้อมกัน
