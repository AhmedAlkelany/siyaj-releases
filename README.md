# 🛡️ Siyaj Cybersecurity Suite (`com.siyaj.security`)

**Your Personal SOC, On-Device AI & Mobile Cybersecurity Defense Suite for Android.**

[![Latest Release](https://img.shields.io/github/v/release/AhmedAlkelany/siyaj-releases?style=flat-square&color=38bdf8)](https://github.com/AhmedAlkelany/siyaj-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B-10b981?style=flat-square)](https://siyaj-site.vercel.app)
[![Architecture](https://img.shields.io/badge/Stack-Flutter%20%7C%20Kotlin%20%7C%20Cloudflare%20Workers%20%7C%20Firebase-0f172a?style=flat-square)](https://siyaj-site.vercel.app)

🌐 **Official Website & Direct Download:** [https://siyaj-site.vercel.app](https://siyaj-site.vercel.app)  
🔒 **Privacy Policy:** [https://siyaj-site.vercel.app/privacy](https://siyaj-site.vercel.app/privacy)

---

## 📌 Overview

**Siyaj** is an all-in-one Android Blue-Team and personal cybersecurity application built around a **privacy-first, local-first architecture**. It brings enterprise SOC/SIEM concepts—such as real-time alert triage, Magic-Bytes binary inspection, cloud URL sandboxing, and active defense canary traps—directly to mobile users without sacrificing privacy.

---

## 🚀 Key Security Modules

- **🛡️ Personal SIEM & App AI Guard:** Locally monitors user-selected messaging and email notifications (WhatsApp, Telegram, Messenger, Gmail, SMS) to detect account takeover alerts, extract attacker IPs/IOCs, and generate instant SOAR containment steps.
- **🔬 Full Storage Magic-Bytes Scanner:** Native Kotlin scanner that inspects true binary file headers (`EXE_PE`, `ELF`, `DEX`, `ZIP/APK`) across photos, videos, and PDFs to uncover disguised malware and polyglot payloads, paired with one-tap **VirusTotal SHA-256** verification.
- **🧪 Cloud Zero-Click Safe View Sandbox:** Detonates suspicious URLs inside an isolated **Cloudflare Worker** container with SSRF protection to trace hidden redirect chains, detect forced downloads and credential/OTP phishing forms, and render remote previews without exposing the user's IP.
- **🎯 Active Defense Canary Traps:** Generates private decoy tracking links that log unauthorized visitor IP, ISP, geolocation, and device/browser fingerprint directly to the owner's private Firestore record.
- **🧠 On-Device Siyaj-ML & Community Threat Radar:** Evaluates phishing URLs locally in `<1ms` with zero external data transfer, reinforced by anonymized SHA-256 community IOCs.
- **🔐 Privacy & Endpoint Shields:** 100% local Anti-Clipper (crypto/IBAN clipboard protection), installed-app permission auditing, Wi-Fi/Proxy guard, k-Anonymity breach checks (HIBP/XposedOrNot), and mutual-consent Remote Family Guardian.

---

## 🏗️ Security Architecture & Hardening

- **Zero Hardcoded Secrets:** All third-party API keys (VirusTotal, AI providers) are isolated inside a Cloudflare Workers proxy (`siyaj-api-proxy`)—verified clean via static APK asset auditing.
- **RS256 JWT Authentication & Rate Limiting:** Every protected API endpoint (`/ai`, `/vt/url`, `/vt/hash`, `/safe-view`) cryptographically verifies **Firebase ID Tokens** via Google X.509 public certificates and enforces per-user rate limits (`401`/`429`).
- **Multi-Provider AI Failover:** Resilient AI orchestration supporting **Gemini → Groq → OpenRouter → Claude / OpenAI** fallback.
- **Least-Privilege Firestore Rules:** Strict UID-scoped access control preventing IDOR across user scans, AI sessions, and Canary Trap hit logs.
- **Signed Releases & OTA Updates:** Signed with a permanent release keystore (`com.siyaj.security`), distributed via GitHub Releases with public **SHA-256 checksums** and an automated in-app updater backed by `version.json`.

---

## 📥 Installation & Integrity Verification

1. Download the latest signed APK from [siyaj-site.vercel.app](https://siyaj-site.vercel.app) or [GitHub Releases](https://github.com/AhmedAlkelany/siyaj-releases/releases/latest).
2. *(Optional)* Verify the APK's SHA-256 hash against the official checksum published on the website.
3. Install directly on Android 8.0+. Future releases update seamlessly over the existing installation.

---

## 👤 Author

**Ahmed Khalfallah (Alkelany)**  
Cybersecurity & SOC Analyst | Computer Science  
🔗 GitHub: [@AhmedAlkelany](https://github.com/AhmedAlkelany)
