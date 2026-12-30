# Automated Receipt & Invoice LINE Chatbot — ChaJen Invoice

ระบบแชทบอทบน LINE สำหรับอ่านข้อมูลจากรูปใบเสร็จและบิลค่าใช้จ่ายแล้วบันทึกลงตารางอัตโนมัติ พัฒนาขึ้นระหว่างการฝึกงานสหกิจศึกษาตำแหน่ง IT Support ที่บริษัท อิมาน อินดัสเตรียล (ไทยแลนด์) จำกัด (30 มิถุนายน – 17 ตุลาคม 2568, พัฒนาเป็นทีม 2 คน) โดยเชื่อมต่อ **LINE Messaging API**, **Make.com**, **Google Gemini API (`gemini-2.0-flash-exp`)** และ **Google Sheets** เพื่อลดเวลาและข้อผิดพลาดจากการคีย์ข้อมูลด้วยมือ

> **Confidentiality Note:** ไฟล์ Make.com Blueprint (`.json`), ข้อมูลใบเสร็จจริง, ข้อมูลบัญชี/ตัวเลข และรหัสการเชื่อมต่อถูกสงวนหรือปิดทับเพื่อความปลอดภัยและความเป็นส่วนตัว โดยนำเสนอผ่านภาพหน้าจอ ผังการทำงาน (Architecture) และข้อมูลตัวอย่างแทน

## Features

- **Receipt Image Extraction (Multimodal AI):** รับรูปภาพใบเสร็จ ตรวจสอบว่าเป็นใบเสร็จจริงหรือไม่ สกัดข้อมูล 6 ฟิลด์ (`Category`, `Name`, `Invoice Number`, `Amount`, `Date`, `Time`) ให้อยู่ในรูป JSON ผ่าน Regex + JSON Parser แล้วบันทึกลง Google Sheets อัตโนมัติ
- **Category Classification:** กำหนดหมวดหมู่หลักใน Prompt ได้แก่ `บิลธนาคาร`, `ค่าไฟ`, `ค่าน้ำ` และ `อื่นๆ` (ในตารางใช้งานจริงมีการแยกแท็บและพบชื่อหมวดย่อยเช่น `ค่าไฟฟ้า`, `ใบเสร็จธนาคาร` และ `สลิปธนาคาร`)
- **Natural Language Total Summary (`ยอดรวม...`):** ดึงรายชื่อหมวดหมู่จากชีตส่งให้ Gemini แปลงคำสั่งภาษาไทยเป็น Regex Pattern เพื่อคำนวณยอดรวมเฉพาะหมวดหรือรวมทั้งหมด
- **Latest Record Lookup (`รายการล่าสุด`):** ดึงรายการล่าสุดจาก Google Sheets มาแสดงผลในแชททันที
- **Undo / Delete Last Entry (`ยกเลิก` หรือ `ลบ`):** ลบแถวล่าสุดออกจากชีตพร้อมส่ง Push Message ยืนยัน
- **Conversational Persona (`ชาเย็น`) & Rich Menu:** รองรับการทักทาย แชททั่วไป สติกเกอร์ และเมนูลัด (Rich Menu) สำหรับกดเรียกคำสั่งที่ใช้บ่อย

## Architecture & Workflow

```mermaid
flowchart TD
    A["LINE User"] -->|Webhook| B["Make.com: Watch Events"]
    B --> C{"Message Type"}

    C -->|Image| D["Download Message Attachment"]
    D --> E["Gemini: Upload File"]
    E --> F["Gemini 2.0 Flash: Extract Receipt JSON"]
    F --> G{"Is Receipt?"}
    G -->|Yes| H["Text Parser (Regex) + Parse JSON"]
    H --> I["Google Sheets: Add Row"]
    I --> J["LINE Reply: Saved Summary"]
    G -->|No| K["LINE Push: Not a Receipt"]

    C -->|Sticker| L["Gemini 2.0 Flash: ChaJen Persona"]
    L --> M["LINE Reply"]

    C -->|Text| N["Set Variable: Detect Command"]
    N -->|Chat| O["Gemini 2.0 Flash: ChaJen Persona"]
    O --> P["LINE Reply"]
    N -->|"รายการล่าสุด"| Q["Google Sheets: Search Rows"]
    Q --> R["LINE Reply"]
    N -->|"ยกเลิก / ลบ"| S["Google Sheets: Search Rows"]
    S --> T["Google Sheets: Delete Row"]
    T --> U["LINE Push: Deleted Confirmation"]
    N -->|"ยอดรวม..."| V["Get Categories + Gemini NLU to Regex"]
    V --> W{"All or Specific Category?"}
    W -->|".* (All)"| X["Search Rows + Numeric Aggregator"]
    W -->|Specific| Y["Search Rows (Regex) + Numeric Aggregator"]
    X --> Z["LINE Reply: Total"]
    Y --> Z
```

## Sample JSON Output (Mock Data)

ตัวอย่างโครงสร้าง JSON ที่สกัดได้จากภาพใบเสร็จก่อนแยกฟิลด์บันทึกลง Google Sheets:

```json
{
  "Category": "บิลธนาคาร",
  "Name": "ตัวอย่าง",
  "Invoice Number": "123456789",
  "Amount": 1500.50,
  "Date": "11 กันยายน 2568",
  "Time": "14:30"
}
```

## Tech Stack

| Component | Technology / Module |
| :--- | :--- |
| Messaging Channel | LINE Official Account & LINE Messaging API (`Watch Events`, `Download a Message Attachment`, `Send a Reply Message`, `Send a Push Message`) |
| Workflow Automation | Make.com (`Router`, `Set variable`, `Text aggregator`, `Numeric aggregator`) |
| Multimodal AI & NLU | Google Gemini API (`gemini-2.0-flash-exp` — ณ วันที่พัฒนา) |
| Data Parsing | `Text parser (Match pattern)` + `JSON (Parse JSON)` |
| Data Storage | Google Sheets (`Add a Row`, `Search Rows`, `Delete a Row`) |

## Google Sheets Schema (`Invoice Working Update`)

| Column | Header | Description |
| :---: | :--- | :--- |
| A | `Category` | หมวดหมู่บิล (`บิลธนาคาร`/`ใบเสร็จธนาคาร`/`สลิปธนาคาร`, `ค่าไฟ`/`ค่าไฟฟ้า`, `ค่าน้ำ`, `อื่นๆ`) |
| B | `Name` | ชื่อผู้จ่าย/บริษัท |
| C | `Invoice Number` | เลขที่ใบเสร็จ/เลขอ้างอิง |
| D | `Amount` | จำนวนเงิน (บาท) |
| E | `Date` | วันที่ในใบเสร็จ |
| F | `Time` | เวลาในใบเสร็จ (ถ้าไม่มีใส่ `-`) |

## Screenshots

### 1. Make.com Workflow & Configuration
![Make.com Workflow Overview](assets/01-workflow-overview.png)
![Execution History and Usage](assets/02-workflow-execution-history.png)
![Gemini Prompt Configuration](assets/09-module-gemini-prompt.png)

### 2. LINE Developers Console Setup
![LINE Developers Console](assets/03-line-developers-console.png)

### 3. LINE Chatbot (Add Friend, Greeting, Receipt Extraction & Rich Menu)
<p align="center">
  <img src="assets/07-line-add-friend.png" alt="Add Friend" width="200" />
  <img src="assets/04-line-greeting-chat.png" alt="Greeting and Chat" width="200" />
  <img src="assets/05-line-receipt.png" alt="Receipt Extraction" width="200" />
  <img src="assets/06-line-richmenu-summary.png" alt="Rich Menu and Summary" width="200" />
</p>

### 4. Google Sheets Output (Sanitized)
![Google Sheets Output](assets/08-google-sheets-output.png)

## Evaluation & Lessons Learned

- จากการประเมินกลุ่มตัวอย่าง ประสิทธิภาพระบบและความพึงพอใจของผู้ใช้งานอยู่ในระดับ**ปานกลาง**
- **ข้อจำกัดและประเด็นที่พบจริง:**
  - ความแม่นยำขึ้นอยู่กับคุณภาพภาพใบเสร็จ เช่น แสงน้อย กระดาษยับ และรูปแบบบิลที่หลากหลาย
  - ชื่อหมวดหมู่ที่บันทึกจริงมีหลายคำที่มีความหมายใกล้กัน (เช่น `บิลธนาคาร` กับ `ใบเสร็จธนาคาร`/`สลิปธนาคาร`) และมีโอกาสเกิดข้อมูลซ้ำเมื่อส่งบิลใบเดิมหลายครั้ง
- **แนวทางพัฒนาต่อ:** เพิ่มการตรวจสอบความถูกต้องและตรวจจับรายการซ้ำด้วย `Invoice Number`, คุมมาตรฐานชื่อหมวดหมู่ ให้เป็นค่าเดียวกัน และเพิ่มขั้นตอนให้ผู้ใช้กดยืนยันก่อนบันทึกลงชีต
