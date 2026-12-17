# Security Policy — ZERO IDE

## Binary Integrity Verification (SHA-256)

Before running any downloaded executable, verify its SHA-256 checksum against the official release values below:

| File | SHA-256 |
| :--- | :--- |
| `ZERO.IDE.Setup.1.0.0.exe` | `E4915AB3CA86A336730270B1C141CDDF7184488B0A0395CCF8B373DD44965B36` |
| `ZERO.IDE.1.0.0.exe` | `EC2067E571EFCF3E28D2A774BAC26A04AAFB00D259BDCD602E4F4C10AF83974C` |

Verify on Windows PowerShell:
```powershell
Get-FileHash -Algorithm SHA256 .\ZERO.IDE.Setup.1.0.0.exe
```

## Runtime Security Architecture

1. **Workspace Path Boundary Enforcement**:
   - File read/write tools resolve canonical paths and strictly enforce workspace root boundaries (`#isInsideRoot`), rejecting attempts to read or modify files outside the opened project directory.
2. **Command Approval Gate**:
   - External CLI execution can require explicit user approval before running shell commands.
3. **HTML / XSS Sanitization**:
   - All AI-generated Markdown and HTML responses rendered in the chat UI are sanitized via **DOMPurify** before DOM insertion.
4. **Pre-Turn Checkpoints (`.zero-backups`)**:
   - Before modifying project files, ZERO IDE creates turn-scoped backup snapshots (covering both disk files and unsaved editor buffers) for 1-click rollback.
5. **OS-Encrypted API Key Storage (`safeStorage` / DPAPI)**:
   - Provider API keys entered in ZERO IDE are encrypted via Electron's `safeStorage` (Windows DPAPI) before being persisted locally (`enc:...`), and are transmitted only to the AI provider endpoint explicitly configured by the user.

## Reporting a Vulnerability

Please report security concerns via [GitHub Issues](https://github.com/mohamedroushdy1/ziroide/issues) or mark confidential reports accordingly.
