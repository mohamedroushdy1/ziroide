<div align="center">

# ⚡ ZERO IDE

**AI-Native Desktop Code Editor for Windows (x64)**  
*Built for speed, deep project-wide diagnostics, and autonomous AI coding.*

[![Official Website](https://img.shields.io/badge/Official%20Website-zeroide--9d4d7.web.app-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://zeroide-9d4d7.web.app)
[![Latest Release](https://img.shields.io/github/v/release/mohamedroushdy1/ziroide?style=for-the-badge&color=10b981&label=Download)](https://github.com/mohamedroushdy1/ziroide/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mohamedroushdy1/ziroide/releases/latest)

[⬇️ Download Windows Installer (.exe)](https://github.com/mohamedroushdy1/ziroide/releases/latest/download/ZERO.IDE.Setup.1.0.0.exe) · [📦 Download Portable (.exe)](https://github.com/mohamedroushdy1/ziroide/releases/latest/download/ZERO.IDE.1.0.0.exe) · [🌐 Official Portal](https://zeroide-9d4d7.web.app)

</div>

---

## ✨ What is ZERO IDE?

**ZERO IDE** is a modern AI-powered code editor designed for developers working with **Flutter/Dart, JavaScript, TypeScript, Python, and 3D/Blender workflows**.  
It combines a responsive Monaco-powered editor with **dual autonomous AI engines**, **workspace-wide real-time error detection**, and **instant restore checkpoints**.

> **Note:** This repository hosts official binary releases, documentation, and issue tracking for **ZERO IDE** (closed-source distribution).

---

## 🚀 Key Highlights

- **Dual Autonomous AI Engines**:
  - **ZERO-IDE Agent**: Deeply integrated with live editor buffers, targeted line-level edits, automatic post-edit verification (`get_problems`), and 1-click rollback checkpoints.
  - **Goose (Block) — Pre-Bundled**: Comes built right inside the installer (no separate CLI installation required). Switch engines anytime from the chat panel.
- **Any AI Model / Any Provider**:
  - Run **100% offline** with **Ollama**, route locally via **OmniRoute**, or connect **OpenAI, Google Gemini, Anthropic Claude, OpenRouter, and DeepSeek**.
- **Workspace-Wide Diagnostics**:
  - Detects errors across **all files in your project (both open and closed)** — including live **Dart Language Server (LSP)**, `dart analyze`, TypeScript (`tsc`), JavaScript, and JSON.
- **Flutter & Mobile Ready**:
  - Built-in device picker, Run/Debug console, and instant live error reporting as you type.
- **Google Account Sync**:
  - Secure Google Sign-In via the [Official Portal](https://zeroide-9d4d7.web.app) synced automatically with the desktop app.
- **Integrated Terminal & Themes**:
  - Multi-tab PowerShell terminal, VSIX extension support, and multiple Dark/Light themes.

---

## 📥 Download & Installation

| Package | Best For | Link |
| :--- | :--- | :--- |
| **ZERO IDE Setup 1.0.0.exe** | Standard Windows installation with Start Menu & Desktop shortcuts | [Download Installer](https://github.com/mohamedroushdy1/ziroide/releases/latest/download/ZERO.IDE.Setup.1.0.0.exe) |
| **ZERO IDE 1.0.0.exe** | Running directly from any folder or USB without installing | [Download Portable](https://github.com/mohamedroushdy1/ziroide/releases/latest/download/ZERO.IDE.1.0.0.exe) |

### SHA-256 Checksums (v1.0.0)
- `ZERO.IDE.Setup.1.0.0.exe`: `E4915AB3CA86A336730270B1C141CDDF7184488B0A0395CCF8B373DD44965B36`
- `ZERO.IDE.1.0.0.exe`: `EC2067E571EFCF3E28D2A774BAC26A04AAFB00D259BDCD602E4F4C10AF83974C`

See [SECURITY.md](./SECURITY.md) and [PRIVACY.md](./PRIVACY.md) for full details on path isolation, local API key storage, and Google Sign-In session sync.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **RAM:** 4 GB minimum (8 GB+ recommended)
- **Disk Space:** ~500 MB free space
- **Optional:** Flutter/Dart SDK on `PATH` (for Flutter projects), Ollama (for offline local models)

---

## 📊 Exact Language & Integration Scope

To keep capabilities 100% transparent:

| Feature / Language | Support Level in v1.0.0 |
| :--- | :--- |
| **Dart / Flutter** | Full live **Dart Language Server (LSP)** while typing + `dart analyze` across open and closed files (requires Dart/Flutter SDK on `PATH`). |
| **JavaScript / JSON** | Full syntax validation via V8 parser (`vm.Script`) & `JSON.parse` across open and closed files (ESM files use structural bracket validation). |
| **TypeScript** | Full compiler diagnostics (`tsc --noEmit`) when `tsconfig.json` and local `tsc` exist in the project. |
| **Python / CSS / C-like** | Structural bracket & block validation across open and closed files (full external linter like `py_compile` / `ruff` is not bundled). |
| **VSIX Extensions** | Supports editor themes, grammars, and snippet packages; complex VS Code extension host APIs are not guaranteed. |
| **Blender 3D MCP** | Connects to a local Blender MCP socket when Blender + the MCP bridge add-on are running. |

See [TESTING.md](./TESTING.md), [SECURITY.md](./SECURITY.md), and [PRIVACY.md](./PRIVACY.md) for automated test coverage (33 suites / 490 tests) and security details.

---

## 🧭 Quick Start

1. Download and launch **ZERO IDE** (Installer or Portable).
2. Sign in with **Google** via the official web portal when prompted.
3. Open your project folder (**File → Open Folder...**).
4. Pick your AI Provider & Model in the right-hand chat panel, and toggle between **ZERO-IDE** and **Goose (Block)** anytime.

---

<div dir="rtl">

## 🇸🇦 دليل سريع باللغة العربية

**ZERO IDE** هو محرر أكواد متكامل مدعوم بالذكاء الاصطناعي لنظام ويندوز (x64)، يجمع بين سرعة **Monaco Editor** ووجود محركي ذكاء اصطناعي (**ZERO-IDE Agent** و**Goose** المدمج تلقائياً داخل البرنامج)، مع فحص أخطاء فوري لجميع ملفات المشروع المفتوحة والمغلقة.

### التحميل والتثبيت
- **برنامج التثبيت العادي (`ZERO IDE Setup 1.0.0.exe`)**: يثبّت البرنامج وينشئ اختصاراً على سطح المكتب وقائمة ابدأ.
- **النسخة المحمولة (`ZERO IDE 1.0.0.exe`)**: تعمل مباشرة بدون تثبيت.
- **لا يحتاج تثبيتاً إضافياً لـ Goose**: أداة Goose مضمّنة جاهزة داخل كلا النسختين.

### البداية السريعة
1. افتح البرنامج وسجّل الدخول بحساب **Google** عبر [الموقع الرسمي](https://zeroide-9d4d7.web.app).
2. افتح مجلد مشروعك من **File → Open Folder...**.
3. اختر مزود الذكاء الاصطناعي والموديل، وبدّل بين **ZERO-IDE** و**Goose (Block)** بضغطة واحدة.

</div>
