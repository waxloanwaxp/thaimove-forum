# ผู้ช่วย AI ส่วนตัว (Personal AI Assistant)

เว็บแอปพลิเคชันผู้ช่วย AI ส่วนตัวที่มีใบหน้าเคลื่อนไหวได้ สื่อสารภาษาไทยแบบเรียลไทม์ ผ่าน **Gemini Live API** พร้อมฟีเจอร์โหมดนาฬิกาพักจอสำหรับหน้าจอ OLED และรองรับการติดตั้งเป็น PWA (Progressive Web App)

## ✨ ฟีเจอร์หลัก

- 🤖 **ใบหน้า AI เคลื่อนไหวแบบเรียลไทม์** — ตา ปาก และอารมณ์เปลี่ยนไปตามสถานะ (ฟัง คิด ดีใจ ง่วง ปกติ)
- 🎤 **คุยด้วยเสียงภาษาไทย** — เชื่อมต่อ Gemini Live API ผ่าน WebSocket รองรับสตรีมมิ่งเสียง 16kHz เข้า / 24kHz ออก
- 📱 **เปิดแอปบน Android** — สั่งเปิด Spotify, YouTube, Netflix ผ่าน Android Intent (ต้องรันใน WebView ที่มี `AndroidBridge`)
- 🌙 **โหมดนาฬิกาพักจอ (Standby Clock)** — นาฬิกาดำสนิทเลื่อนตำแหน่งเล็กน้อยทุกนาที ป้องกันจอ OLED ไหม้
- 📦 **PWA Ready** — ติดตั้งเป็นแอปบนหน้าจอหลัก ใช้งานเต็มจอ รองรับ Wake Lock กันหน้าจอมืด
- 🔒 **เก็บ API Key ในเครื่อง** — บันทึกใน `localStorage` เท่านั้น ไม่ส่งไปเซิร์ฟเวอร์อื่น

## 🚀 เริ่มใช้งาน

### 1. เปิดใช้งานผ่าน GitHub Pages
เว็บไซต์พร้อมใช้งานที่: **https://[username].github.io/[repo-name]/**

### 2. ตั้งค่า Gemini API Key
1. กดปุ่ม **⚙️ ตั้งค่า API** ที่มุมขวาบน
2. ใส่ **Gemini API Key** (สร้างได้ที่ [Google AI Studio](https://aistudio.google.com/apikey))
3. กด **บันทึก**

### 3. เริ่มคุย
- กดปุ่ม **ไมค์** (วงกลมสีฟ้า) เพื่อเริ่มสนทนา
- พูดภาษาไทยได้เลย เช่น: *"เปิดเพลงชิลๆ ใน Spotify"* หรือ *"เล่น lofi hip hop บน YouTube"*

### 4. โหมดทดสอบ (ไม่ต้องใช้ API Key)
- กดปุ่ม **ทดสอบ** → เลือกอารมณ์ต่างๆ หรือกด **ทดสอบขยับปาก** เพื่อดูการเคลื่อนไหวของใบหน้า
- กด **นาฬิกาพักจอ** เพื่อลองโหมด Standby Clock

## 🛠️ เทคโนโลยีที่ใช้

- **Frontend**: HTML5, CSS3 (CSS Variables), Vanilla JavaScript (ES6+)
- **AI**: Google Gemini Live API (WebSocket BidiGenerateContent)
- **Audio**: Web Audio API (ScriptProcessorNode สำหรับ Android WebView รุ่นเก่า)
- **PWA**: Web App Manifest, Service Worker (optional), Screen Wake Lock API
- **Android Bridge**: `window.AndroidBridge.openApp(app, query)` สำหรับ Intent native

## 📁 โครงสร้างโปรเจกต์

```
.
├── index.html          # ไฟล์หลัก (Single-file app)
├── .gitignore          # ไฟล์ที่ไม่ต้อง commit
└── README.md           # เอกสารนี้
```

## ⚙️ การพัฒนาต่อ (Development)

### รันในเครื่อง (Local)
เนื่องจากใช้ WebSocket และ Microphone ต้องรันบน **HTTPS** หรือ **localhost**:
```bash
# ใช้ Python HTTP server (ง่ายที่สุด)
python -m http.server 8000
# เปิด http://localhost:8000
```

### Build สำหรับ Production
โปรเจกต์นี้เป็น Single-file HTML ไม่ต้อง build step ใดๆ

## 🔐 ความปลอดภัย & ความเป็นส่วนตัว

- API Key เก็บใน `localStorage` ของเบราว์เซอร์เท่านั้น
- ไม่มีเซิร์ฟเวอร์กลาง ไม่ส่งข้อมูลไปที่ไหนนอกจาก Gemini API โดยตรง
- ไมโครโฟนใช้งานเฉพาะเวลาที่กดปุ่มไมค์เท่านั้น

## 📄 License

MIT License — ใช้งานได้อิสระทั้งส่วนตัวและเชิงพาณิชย์

---

<p align="center">สร้างด้วย ❤️ สำหรับผู้ใช้ภาษาไทย</p>