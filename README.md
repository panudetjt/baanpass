# baanpass — ป้ายงวดค่าส่วนกลาง

เว็บสแตติกสำหรับออกและตรวจ **ป้ายงวดค่าส่วนกลาง** ของนิติบุคคลหมู่บ้านจัดสรร
ทำงานบน Cloudflare Workers (Static Assets) แบบ client-side ล้วน ไม่มีเซิร์ฟเวอร์ ไม่มีฐานข้อมูล
และไม่มีการเก็บรหัสลับไว้ที่ใดนอกจากเบราว์เซอร์ของผู้ใช้

- หน้าตรวจป้าย (สาธารณะ): <https://baanpass.panudet.dev/>
- หน้าห้องทำงานเจ้าหน้าที่: <https://baanpass.panudet.dev/office/>

## ภาพรวม

ระบบแบ่งเป็น 2 หน้าเว็บสแตติกใน Worker เดียวกัน (`baanpass`)

| หน้า | ไฟล์ | หน้าที่ |
| --- | --- | --- |
| ตรวจป้ายส่วนกลาง | `public/index.html` | สแกน QR บนป้ายหรือเปิดลิงก์ `?s=` แล้วบอกทันทีว่าป้ายจริง ปลอม หมดอายุ หรือเป็นงวดล่วงหน้า |
| ห้องทำงานเจ้าหน้าที่ | `public/office/index.html` | ออกป้าย (พิมพ์/PDF/PNG), สร้างการ์ดประจำรถเก็บขยะ, ตรวจป้ายด้วย QR หรือรหัส 6 หลัก, สร้างค่า DNS TXT สำหรับกุญแจสาธารณะ |

### หลักการสำคัญ

1. **รหัสลับโครงการ (secret) อยู่ในเครื่องผู้ใช้เท่านั้น** — ไม่ถูกส่งไปเซิร์ฟเวอร์ใด ๆ
2. **กุญแจสาธารณะสำหรับตรวจถูกค้นผ่าน DNS** — เก็บเป็น TXT ที่ `_key.<โดเมน>` (หลักเดียวกับ DKIM)
   เว็บตรวจป้ายจึงไม่ต้อง deploy ใหม่เวลาหมุนกุญแจ และรองรับหลายเรคคอร์ดพร้อมกัน
3. **ลายเซ็น Ed25519 ฝังใน QR** — รูปแบบข้อความ:
   `2:<บ้านเลขที่>:<รหัสงวด>:<cgg>:<ลายเซ็น base32>`
   - `cgg` = เลข 3 หลัก คือ index สี (0–7), สัญลักษณ์ (0–5), กรอบ (0–4)
   - ข้อความที่เซ็นคือ `CF2:<บ้านเลขที่>:<รหัสงวด>:<cgg>`
4. **ลายป้ายแต่ละงวด deterministic** — คำนวณจาก `HMAC-SHA256(secret, "look|" + cycleId)`
   โดยมีเงื่อนไขกันซ้ำ/กันสับสน (สลับพื้นสว่าง-มืด, ต่างจาก 2 งวดก่อนทั้งสี/รูป/กรอบ,
   รูปทรงติดกันต้องไม่คล้ายกันเมื่อเบลอ, งวดติดกันสลับพื้นสว่าง-มืด)
5. **รหัส 6 หลักสำรอง** — `HMAC(secret, "code|" + บ้านเลขที่ + "|" + cycleId) % 1e6`
   ใช้กรอกตรวจแทนการสแกน QR ได้

### รหัสงวด

- `h` = ปีละ 2 รอบ (`H1` ม.ค.–มิ.ย., `H2` ก.ค.–ธ.ค.) → `YYYY-H1`, `YYYY-H2`
- `q` = รายไตรมาส (`Q1`–`Q4`) → `YYYY-Q1` … `YYYY-Q4`
- `m` = รายเดือน → `YYYY-MM`
- เริ่มนับจากปี `Y0 = 2024`
- ตรวจความถูกต้องของช่วงเวลาเทียบกับวันที่ของเครื่อง: ก่อน `start` = "ยังไม่เริ่มใช้",
  หลัง `end` = "หมดอายุ"

### รูปแบบเรคคอร์ด DNS

```
Name:    _key.baanpass.panudet.dev
Type:    TXT
Content: v=bp1; k=<กุญแจสาธารณะ Ed25519 hex 64 ตัว>; n=<ชื่อโครงการ base64url>
```

หน้าเว็บถามผ่าน DNS-over-HTTPS (`cloudflare-dns.com/dns-query` และ `dns.google/resolve`)
โดยมี timeout 5 วินาที และ fallback ไปใช้ค่าที่แคชใน `localStorage` เมื่อออฟไลน์

## Architecture

```mermaid
flowchart LR
    subgraph Client["Browser (client-side only)"]
        Office["/office/<br/>ออกป้าย · การ์ดรถ · ตรวจป้าย"]
        Verifier["/<br/>ตรวจป้ายส่วนกลาง"]
        Crypto["Web Crypto<br/>+ noble-ed25519<br/>+ qrcode-generator<br/>+ jsQR"]
    end

    subgraph CF["Cloudflare"]
        Worker["Worker: baanpass<br/>Static Assets จาก public/<br/>baanpass.panudet.dev"]
        DNS["DNS zone panudet.dev<br/>TXT _key.baanpass.panudet.dev"]
        DoH["DoH JSON API<br/>cloudflare-dns.com · dns.google"]
    end

    Staff["เจ้าหน้าที่"] --> Office
    Public["ผู้ตรวจ / รถเก็บขยะ"] --> Verifier

    Office --> Worker
    Verifier --> Worker

    Office --> Crypto
    Verifier --> Crypto

    Office -->|"ถาม/เช็ก TXT _key.host"| DoH
    Verifier -->|"ถาม TXT _key.host"| DoH
    DoH --> DNS

    Office -.->|"ป้ายที่พิมพ์แล้ว + QR"| Sign["ป้ายบนรั้ว / ถังขยะ"]
    Sign -->|"สแกน QR"| Verifier
    Office -.->|"ลิงก์ ?s=... หรือรหัส 6 หลัก"| Verifier
```

### ลำดับการออกป้าย (Signing / Issue)

```mermaid
sequenceDiagram
    autonumber
    actor Staff as เจ้าหน้าที่
    participant UI as /office/ (JS)
    participant WebC as Web Crypto + ed25519
    participant DNS as DoH / DNS TXT

    Staff->>UI: ใส่รหัสลับโครงการ + เลือกงวด/รอบบิล + บ้านเลขที่ หรือ CSV
    UI->>WebC: seed = HMAC-SHA256(secret, "ed25519-seed")
    WebC-->>UI: Ed25519 keypair + fingerprint (SHA-256 ของ pubkey 4 ไบต์แรก)
    UI->>WebC: HMAC(secret, "look|" + cycleId)
    WebC-->>UI: สี / สัญลักษณ์ / กรอบ ของงวดนี้
    UI->>WebC: code6 = HMAC(secret, "code|house|cycleId") % 1e6
    UI->>WebC: Ed25519.sign("CF2:house:cycleId:cgg")
    WebC-->>UI: ลายเซ็น base32
    UI-->>Staff: ป้าย SVG + QR (site/?s=...) + code6
    Staff->>UI: พิมพ์ / บันทึก PDF / PNG / การ์ดรถ
    UI-->>Staff: TXT ที่ต้องตั้ง: _key.{host} = v=bp1, k={pubhex}, n={project}
    Staff->>DNS: สร้าง/อัปเดตเรคคอร์ด TXT
    UI->>DNS: ปุ่ม "เช็กว่า DNS ตรงกับรหัสนี้"
    DNS-->>UI: กุญแจตรง / ไม่ตรง / ยังไม่เจอ
```

### ลำดับการตรวจป้าย (Verification)

```mermaid
sequenceDiagram
    autonumber
    actor Crew as ผู้ตรวจ / รถเก็บขยะ
    participant V as / (ตรวจป้ายส่วนกลาง)
    participant Scan as กล้อง + jsQR
    participant DoH as DoH (Cloudflare / Google)
    participant Ed as noble-ed25519

    Crew->>V: เปิดกล้อง / เลือกรูป QR / เปิดลิงก์ ?s=...
    V->>Scan: อ่าน QR
    Scan-->>V: 2:{house}:{cycleId}:{cgg}:{sig}
    V->>DoH: GET ?name=_key.{host}&type=TXT
    DoH-->>V: v=bp1, k={pubhex}, n={project}
    V->>Ed: verify(sig, "CF2:{house}:{cycleId}:{cgg}", pub)
    alt ลายเซ็นถูกต้อง และอยู่ในงวดปัจจุบัน
        V-->>Crew: ป้ายถูกต้อง (เขียว) + รูปหน้าตาป้ายที่ควรเป็น
    else หมดอายุ หรือเป็นงวดล่วงหน้า
        V-->>Crew: เตือน (เหลือง)
    else ลายเซ็นไม่ตรง / อ่านไม่ได้ / ไม่มีกุญแจ
        V-->>Crew: ป้ายปลอมหรือตรวจไม่ได้ (แดง)
    end
```

### Flowchart การใช้งาน (Swimlane แยก stakeholder)

```mermaid
flowchart LR
    subgraph Staff["เจ้าหน้าที่ (Staff)"]
        direction TB
        S1["เปิด /office/"] --> S2["กรอกรหัส / รับลิงก์"]
        S2 --> S3{"เลือกหน้าจอ"}
        S3 --> S4["ออกป้าย: งวด · บ้าน/CSV · ขนาด"]
        S3 --> S5["การ์ดรถขยะ"]
        S3 --> S6["ตรวจป้าย"]
        S4 --> S7["พิมพ์/แจกป้าย<br/>PDF · PNG · การ์ด"]
        S4 --> S8["คัดลอก DNS TXT<br/>ไปตั้งใน Cloudflare"]
    end

    subgraph Office["ระบบ /office/ (Web App)"]
        direction TB
        O1["ตรวจ gate + fingerprint"] --> O2["สร้างลายงวด + QR Ed25519<br/>+ code6"]
        O2 --> O3["สร้าง SVG / PNG / PDF<br/>+ การ์ดรถ"]
        O2 --> O4{"DNS TXT ตรงกับคีย์?"}
        O1 --> O5["ตรวจ QR / รหัส 6 หลัก"]
    end

    subgraph DNSLane["Cloudflare DNS"]
        direction TB
        D1["TXT _key.{host}<br/>v=bp1, k={pubhex}, n={project}"]
    end

    subgraph VerifyLane["ผู้ตรวจ / หน้า / (Verifier)"]
        direction TB
        V1["สแกน QR / อัปโหลดรูป<br/>หรือเปิดลิงก์ ?s="] --> V2["ดึงกุญแจผ่าน DoH"]
        V2 --> V3["ตรวจ Ed25519 + ช่วงงวด"]
        V3 --> V4{"ผลการตรวจ"}
        V4 --> V5["ผ่าน: ป้ายถูกต้อง"]
        V4 --> V6["เตือน: หมดอายุ/ล่วงหน้า"]
        V4 --> V7["ปฏิเสธ: ปลอม/อ่านไม่ได้"]
    end

    Staff <-->|ใช้ /office/ · รับป้าย + QR + ไฟล์| Office
    Office -->|เช็ก TXT| DNSLane
    Staff -->|ตั้ง TXT| DNSLane
    DNSLane -->|DoH TXT| VerifyLane
    Office -->|QR / ?s= / รหัส 6 หลัก| VerifyLane
```

## โครงสร้างโปรเจกต์

```
baanpass/
├─ public/
│  ├─ index.html          หน้าตรวจป้ายส่วนกลาง (verifier)
│  ├─ office/index.html   ห้องทำงานเจ้าหน้าที่ (sign / card / verify)
│  └─ _headers            security headers ของ Cloudflare Static Assets
├─ wrangler.jsonc         config Worker + assets directory
└─ README.md
```

ไฟล์ CSS, ฟอนต์ (base64 woff2) และไลบรารี `noble-ed25519`, `qrcode-generator`, `jsQR`
ถูกฝังใน HTML ทั้งหมด จึงไม่มีขั้นตอน build และทำงานเป็นไฟล์เดี่ยวได้

## Deployment

ต้องมี Cloudflare account ที่มี Worker ชื่อ `baanpass` และ custom domain
`baanpass.panudet.dev` ผูกอยู่แล้ว (ตั้งค่าผ่าน Cloudflare Dashboard ครั้งเดียว)

```bash
# ครั้งแรก
npx wrangler login

# deploy (อ่านชื่อ worker, compatibility_date และ assets directory จาก wrangler.jsonc)
npx wrangler deploy

# ทดสอบในเครื่อง
npx wrangler dev
```

`_headers` ถูกนำไปใช้โดย Cloudflare โดยอัตโนมัติ:

- `X-Robots-Tag: noindex`
- `Referrer-Policy: no-referrer`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Permissions-Policy: camera=(self)`

## ข้อควรระวังด้านความปลอดภัย

- **รหัสลับโครงการ = สิทธิ์ออกป้าย** ใครได้รหัสไปก็ออกป้ายปลอมได้
  ควรยาว 16 ตัวขึ้นไป และไม่ควรใช้รหัสตัวอย่าง `demo-key-เปลี่ยนก่อนใช้จริง`
- **ลิงก์เจ้าหน้าที่** (`?openExternalBrowser=1&...#secret=...`) มีรหัสลับอยู่ใน fragment
  ส่งเฉพาะคนที่ไว้ใจ และไม่ควรโพสต์สาธารณะ
- **อย่าเปลี่ยน `ที่อยู่เว็บตรวจป้าย` (site) หลังจากพิมพ์ป้ายแล้ว** เพราะ QR บนป้ายเก่าจะชี้ไปที่ URL เดิม
- หากเปลี่ยนรหัสลับหรือชื่อโครงการ ให้เพิ่ม/แก้ TXT `_key.<โดเมน>` (รองรับหลายเรคคอร์ด)
  แล้วตรวจด้วยปุ่มเช็ก DNS ในหน้า `/office/`
- หน้า `/` แสดงชื่อโครงการและลายนิ้วมือกุญแจจากค่า `n` ใน DNS TXT
