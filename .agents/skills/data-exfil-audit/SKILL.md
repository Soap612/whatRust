---
name: data-exfil-audit
description: Audits a Rust + Tauri v2 desktop wrapper for data theft, spyware behavior, unauthorized network connections, and injected scripts.
---

# Data Exfiltration & Privacy Audit (Rust + Tauri)

When asked to audit this repository for data theft or privacy risks, inspect every file in `src/` and `src-tauri/` and report findings with exact `file:line` citations:

1. **Outbound Network & Endpoints**
   - Search for all HTTP/WebSocket clients (`reqwest`, `hyper`, `std::net`, `fetch`, `XMLHttpRequest`, `WebSocket`) and hardcoded URLs or IP addresses.
   - Verify whether any traffic goes anywhere other than official WhatsApp (`*.whatsapp.com`, `*.whatsapp.net`) or GitHub release checks.
2. **Webview Script Injection & DOM Scraping**
   - Check `initialization_script`, `eval()`, and injected JavaScript in Tauri window builders.
   - Verify that injected JS only handles theme/UI tweaks and does NOT read WhatsApp IndexedDB, localStorage, cookies, QR codes, or chat DOM elements to send externally.
3. **Tauri IPC & Capabilities**
   - Inspect `src-tauri/tauri.conf.json`, `capabilities/*.json`, and all `#[tauri::command]` functions.
   - Flag any commands that read arbitrary files, access the clipboard, capture screenshots, log keystrokes, or run shell commands.
4. **Credential & Biometric Storage**
   - Audit how the app lock password/biometrics and isolated session folders store data on disk, checking for plaintext leaks or unencrypted exports.
5. **Dependencies (`Cargo.toml` / `package.json`)**
   - Check for unfamiliar, typosquatted, or obfuscated crates/packages, and check `build.rs` scripts for suspicious build-time network or file activity.
