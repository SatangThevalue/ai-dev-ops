# 🚀 AI-Dev-Ops

> **AI-Powered DevOps Task & System Design Manager for VS Code**  
> ผสานพลังของ GitHub Copilot, Git Hooks, Todo Tree, AI Quality Dashboard และ CI/CD Automation เพื่อเพิ่มประสิทธิภาพทีมพัฒนาแบบครบวงจร — ตั้งแต่การวางแผนงาน ไปจนถึงการ Deploy และ Monitor

[![Version](https://vsmarketplacebadge.apphb.com/version-short/your-publisher-name.ai-dev-ops.svg)](https://marketplace.visualstudio.com/items?itemName=your-publisher-name.ai-dev-ops)
[![Installs](https://vsmarketplacebadge.apphb.com/installs-short/your-publisher-name.ai-dev-ops.svg)](https://marketplace.visualstudio.com/items?itemName=your-publisher-name.ai-dev-ops)
[![GitHub Actions](https://github.com/your-username/ai-dev-ops/actions/workflows/publish.yml/badge.svg)](https://github.com/your-username/ai-dev-ops/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🌟 Features

| ฟีเจอร์ | คำอธิบาย |
|--------|----------|
| ✅ **AI Task Generator** | ใช้ AI สร้างงาน (Tasks) จากบริบท เช่น `“สร้างระบบ login”` → แตกเป็น subtasks + กำหนด priority + estimate time |
| ✅ **Todo Tree Integration** | แสดง `// TODO:` ทั้งหมดในโปรเจกต์เป็น Tree View — จัดกลุ่มตาม priority, ไฟล์, หรือสถานะ |
| ✅ **Metadata Parser** | รองรับรูปแบบ `// TODO [priority: high] [estimate: 3h] Implement auth` — ระบบจะแยกและจัดการให้อัตโนมัติ |
| ✅ **Git Hooks Integration** | ตรวจสอบ `TODO` ก่อน commit → ป้องกันการ commit งานที่ยังไม่เสร็จ |
| ✅ **Auto-Generate System Design** | สร้าง `./docs/SYSTEM_DESIGN.md` ด้วย AI — ครอบคลุม Architecture, Constraints, Technical Decisions, Mermaid Diagrams |
| ✅ **Copilot Instructions Manager** | สร้างและอัปเดต `.github/copilot-instructions.md` — ปรับแต่งบริบทให้ Copilot Chat เข้าใจโปรเจกต์คุณลึกซึ้งยิ่งขึ้น |
| ✅ **AI Quality Dashboard** | วิเคราะห์คุณภาพคำสั่ง AI — ให้คะแนน + แนวโน้มกราฟ + ประวัติการ Validate |
| ✅ **Template Selection** | เลือก Template: Web App, CLI, Microservices, Mobile, VS Code Extension — AI จะปรับคำสั่งให้เหมาะกับประเภทโปรเจกต์ |
| ✅ **Sync with README.md** | ดึงข้อมูลจาก README มาใช้เป็นพื้นฐานของคำสั่ง AI — ลดการทำงานซ้ำซ้อน |
| ✅ **CI/CD Auto-Publish** | ใช้ GitHub Actions ในการ Build, Validate, และ Publish Extension ไปยัง VS Code Marketplace อัตโนมัติ |

---

## ▶️ Installation

### ติดตั้งจาก VS Code Marketplace

1. เปิด VS Code
2. ไปที่ Extensions (`Ctrl+Shift+X`)
3. ค้นหา: **`AI-Dev-Ops`**
4. กด `Install`

> ✅ รองรับ VS Code เวอร์ชัน 1.85 ขึ้นไป

### ติดตั้งแบบ Manual (.vsix)

```bash
# ดาวน์โหลด .vsix จาก GitHub Releases
# แล้วติดตั้งด้วยคำสั่ง:
code --install-extension ai-dev-ops-x.x.x.vsix
```

---

## 🧩 Usage Guide — ใช้งานภายใน VS Code

### 1. 🧠 สร้างงานด้วย AI

> `Ctrl+Shift+P` → พิมพ์:  
> **“AI-Dev-Ops: Create Task from AI Context”**

- ป้อนบริบท เช่น `“ออกแบบระบบชำระเงินด้วย PromptPay”`
- AI จะสร้าง:
	```markdown
	- [High] ออกแบบ API endpoint สำหรับเริ่มต้นการชำระเงิน — 3h
	- [Medium] เชื่อมต่อกับธนาคาร — 5h
	- [Low] เขียน unit test — 2h
	```

### 2. 🌲 ดูและจัดการงานใน Todo Tree

> Sidebar → มองหา “AI-Dev-Ops Tasks”

- คลิกขวาที่ task → “Mark as Done” → เปลี่ยน `TODO` → `DONE`
- ดับเบิลคลิก → ไปยังบรรทัดที่มี `TODO` ในโค้ด

### 3. 🔍 สแกนและ Sync TODO จาก Git

> เรียกใช้: **“AI-Dev-Ops: Scan TODO Comments & Sync Tasks”**

- ระบบจะสแกนทุกไฟล์ → ดึง `// TODO:` → เพิ่มเข้าระบบ task
- ทำงานร่วมกับ Git Hooks ได้

### 4. 📐 สร้างเอกสาร System Design อัตโนมัติ

> เรียกใช้: **“AI-Dev-Ops: Generate System Design Document”**

- ป้อนชื่อโปรเจกต์ เช่น `Food Delivery Platform`
- ผลลัพธ์: `./docs/SYSTEM_DESIGN.md` — พร้อม Mermaid Diagram

```mermaid
graph TD
		A[Mobile App] --> B[API Gateway]
		B --> C[Auth Service]
		B --> D[Order Service]
		D --> E[(PostgreSQL)]
		D --> F[Payment Gateway]
```

### 5. 🤖 สร้าง/อัปเดตคำสั่งสำหรับ GitHub Copilot

> เรียกใช้:  
> - **“AI-Dev-Ops: Generate .github/copilot-instructions.md”**  
> - **“AI-Dev-Ops: Auto-Update Copilot Instructions”**

- เลือก Template → AI ปรับคำสั่งให้เหมาะกับโปรเจกต์
- Sync กับ README.md อัตโนมัติ
- รองรับภาษา: ไทย, อังกฤษ, จีน, ญี่ปุ่น

### 6. 📊 ตรวจสอบคุณภาพคำสั่ง AI

> เรียกใช้:  
> - **“AI-Dev-Ops: Validate Copilot Instructions with AI”** → ให้คะแนน + คำแนะนำ  
> - **“AI-Dev-Ops: Show AI Instructions Quality Dashboard”** → ดูกราฟแนวโน้ม

![Dashboard Preview](https://via.placeholder.com/600x300?text=AI+Quality+Dashboard+Preview)

---

## ⚙️ DevOps Integration

### 🔁 GitHub Actions CI/CD Pipeline

ระบบใช้ GitHub Actions เพื่อ:

- ✅ Validate คุณภาพโค้ด (ESLint, Jest, Scan TODO)
- ✅ Build และ Package Extension (.vsix)
- ✅ Publish อัตโนมัติไปยัง VS Code Marketplace
- ✅ สร้าง GitHub Release พร้อมไฟล์ .vsix
- ✅ แจ้งเตือน Microsoft Teams

> 🔗 ดูไฟล์ Workflow: [`.github/workflows/publish.yml`](./.github/workflows/publish.yml)

### 🔄 Git Hooks (Pre-commit)

เพิ่มไฟล์ `.git/hooks/pre-commit`:

```bash
#!/bin/bash
echo "🔍 AI-Dev-Ops: Scanning for unresolved TODOs..."
git diff --cached --name-only --diff-filter=ACM | xargs grep -n "TODO:" 2>/dev/null && echo "❌ Found TODOs — please convert to tasks or resolve." && exit 1 || echo "✅ No TODOs found. Safe to commit."
```

---

## 📂 Project Structure

```
ai-dev-ops/
├── .github/
│   ├── copilot-instructions.md      ← คำสั่งสำหรับ GitHub Copilot Chat
│   └── workflows/
│       ├── publish.yml              ← CI/CD Publish to Marketplace
│       └── validate.yml             ← Validate quality on PR
├── docs/
│   └── SYSTEM_DESIGN.md             ← ไฟล์ออกแบบระบบ (สร้างด้วย AI)
├── src/
│   ├── extension.ts
│   ├── ai/
│   │   ├── copilotAI.ts
│   │   ├── systemDesignGenerator.ts
│   │   └── copilotInstructionsGenerator.ts
│   ├── task/
│   │   ├── taskManager.ts
│   │   └── taskTreeView.ts
│   ├── git/
│   │   └── gitHookScanner.ts
│   └── dashboard/
│       ├── qualityDashboard.ts
│       └── qualityHistoryManager.ts
├── package.json
├── tsconfig.json
├── CHANGELOG.md
└── README.md
```

---

## 🛠️ Development Setup

### ติดตั้ง Dependencies

```bash
npm install -g yo generator-code vsce
npm install
```

### รันในโหมด Development

```bash
npm run compile
# กด F5 ใน VS Code เพื่อทดสอบ Extension
```

### Build & Package

```bash
npm run package  # สร้างไฟล์ .vsix
```

### Publish ด้วยตนเอง

```bash
npx vsce publish -p <your-personal-access-token>
```

> 🔑 สร้าง PAT จาก: https://aka.ms/vscepat

---

## 📈 AI Quality Dashboard

Dashboard จะแสดง:

- 🎯 **คะแนนคุณภาพล่าสุด** (1-10) — สีเขียว/เหลือง/แดง
- 📈 **กราฟแนวโน้ม** — เปรียบเทียบคะแนนตามเวลา
- 📜 **ประวัติการ Validate** — พร้อม feedback จาก AI
- 💡 **Auto-Suggestions** — คำแนะนำในการปรับปรุงคำสั่ง

> เรียกใช้: `AI-Dev-Ops: Show AI Instructions Quality Dashboard`

---

## 🧪 Validate & Testing

### รันการ Validate ก่อน Publish

```bash
npx vsce validate
npm run lint
npm test
```

### Workflow สำหรับ Pull Request

ไฟล์ [`.github/workflows/validate.yml`](./.github/workflows/validate.yml) จะทำงานอัตโนมัติเมื่อเปิด PR — ตรวจสอบ:

- โครงสร้าง Extension
- การมีอยู่ของ `copilot-instructions.md`
- จำนวน `TODO` comments
- Lint และ Unit Tests
- คุณภาพ AI Instructions

---

## 🤝 Contribution

ยินดีรับ contributions ทุกรูปแบบ!

1. Fork repository
2. สร้าง branch (`git checkout -b feature/your-feature`)
3. Commit การเปลี่ยนแปลง (`git commit -am 'Add some feature'`)
4. Push (`git push origin feature/your-feature`)
5. เปิด Pull Request

---

## 📜 License

```text
MIT License

Copyright (c) 2025 AI-Dev-Ops Team

Permission is hereby granted...
```

> ดูเพิ่มเติมใน [LICENSE](./LICENSE)

---

## 📬 Support & Feedback

- ❓ พบบั๊ก? → [เปิด Issue](https://github.com/your-username/ai-dev-ops/issues)
- 💡 มีไอเดียใหม่? → ส่ง Pull Request หรือติดต่อทีมงาน
- 📧 ติดต่อ: contact@ai-dev-ops.dev

---

## 🙏 Acknowledgements

- [Visual Studio Code API](https://code.visualstudio.com/api)
- [GitHub Copilot](https://github.com/features/copilot)
- [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)
- [vsce](https://www.npmjs.com/package/vsce)
- [Chart.js](https://www.chartjs.org/)
- [Microsoft Teams Webhook](https://github.com/adrianjost/ms-teams-webhook-action)

---

## ✅ สรุป

**AI-Dev-Ops** คือเครื่องมือที่เปลี่ยน VS Code ให้กลายเป็น **ศูนย์บัญชาการ DevOps อัจฉริยะ** — ช่วยทีมพัฒนา:

> ✨ วางแผนงานด้วย AI  
> 🔄 ติดตามงานผ่าน Todo Tree  
> 📐 ออกแบบระบบอัตโนมัติ  
> 🧪 ตรวจสอบคุณภาพ AI  
> 🚀 Deploy ด้วย CI/CD อัตโนมัติ  

