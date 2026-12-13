# leave — หน้า LIFF ของระบบลาและเช็กชื่อ (ภาควิชานิเทศศาสตร์ มรภ.เชียงใหม่)

หน้าเว็บคงที่ที่ริชเมนู LINE OA `@nithedcmru` เปิดผ่าน LIFF
ทำหน้าที่: ยืนยันตัวตนด้วย LINE → ส่ง ID token ให้ Apps Script ตรวจ → (ครั้งแรก) ลงทะเบียนด้วยรหัสนักศึกษา/อีเมลผู้สอน + OTP → ได้ตั๋วใช้ครั้งเดียว → เข้าระบบ

> รีโปนี้ต้องเป็น **public** และ **ห้ามมีความลับ** (Channel secret, Access token ฯลฯ ไม่ใส่ในรีโปนี้)

## ไฟล์
- `index.html` — หน้า LIFF ทั้งหมด
- `config.js` — ค่า `LIFF_ID` และ `API_URL` (ไม่ใช่ความลับ)

## ขั้นตอนติดตั้ง
1. **GitHub**: สร้าง repo `leave` (Public) ใน `nithedcmru` อัปโหลด 3 ไฟล์นี้ แล้ว Settings → Pages → Deploy from a branch → `main` / root จะได้ `https://nithedcmru.github.io/leave/`
2. **LINE Developers**: ใน LINE Login channel `nithedcmru` เดิม → LIFF → Add → ตั้งชื่อ (ภาษาอังกฤษ เช่น `Leave`)
   - Endpoint URL = `https://nithedcmru.github.io/leave/`
   - Size = Full, Scopes = `openid` และ `profile`
   - เก็บ LIFF ID ที่ได้ (รูปแบบ `1234567890-AbCdEfGh`)
3. **แก้ `config.js`**: ใส่ LIFF ID และลิงก์ Web app `/exec` ของไฟล์ "ระบบลา"
4. **Apps Script (ไฟล์ "ระบบลา") → Project Settings → Script Properties**: เพิ่ม `LINE_LOGIN_CHANNEL_ID` = Channel ID ของ LINE Login channel (ตัวเลข `2010318063`)
5. **ริชเมนู**: ปุ่มของระบบลาชี้ไปที่ `https://liff.line.me/<LIFF ID ของระบบลา>`

## การล้างการผูก LINE (เมื่อเปลี่ยนบัญชี LINE)
- นักศึกษา: ลบค่าคอลัมน์ `line_uid`, `line_name`, `registered_at` ของแถวนั้นในแท็บ `Students`
- ผู้สอน: ลบแถวของผู้สอนในแท็บ `TeacherLinks`

## หมายเหตุ
- ถ้า Deploy Apps Script ใหม่ ให้ใช้ Manage deployments → ปากกา → New version เพื่อให้ `/exec` ไม่เปลี่ยน
- ผู้สอนเข้าด้วยอีเมล + OTP จากลิงก์เว็บได้เสมอ LINE เป็นทางลัด
