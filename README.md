<div align="center">

<img src="./logo.png" alt="Siyaj Cybersecurity Logo" width="128" height="128" />

# 🛡️ Siyaj — تطبيق سياج للأمن السيبراني
### Personal SOC & Mobile Cybersecurity Suite for Android & Web

[![Latest Release](https://img.shields.io/github/v/release/AhmedAlkelany/siyaj-releases?style=for-the-badge&color=00E5FF&label=Latest%20Release)](https://github.com/AhmedAlkelany/siyaj-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AhmedAlkelany/siyaj-releases/total?style=for-the-badge&color=10B981&label=Downloads)](https://github.com/AhmedAlkelany/siyaj-releases/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web-0F172A?style=for-the-badge&logo=android&logoColor=3DDC84)](https://siyaj-site.vercel.app/)
[![Website](https://img.shields.io/badge/Official%20Website-siyaj--site.vercel.app-0284C7?style=for-the-badge&logo=vercel&logoColor=white)](https://siyaj-site.vercel.app/)

<p>
  <a href="https://github.com/AhmedAlkelany/siyaj-releases/releases/latest"><strong>⬇️ Download Latest APK (v2.1.0)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://siyaj-site.vercel.app/"><strong>🌐 الموقع الرسمي</strong></a>
  &nbsp;•&nbsp;
  <a href="https://siyaj-site.vercel.app/portal.html"><strong>🖥️ Web Portal</strong></a>
  &nbsp;•&nbsp;
  <a href="https://siyaj-site.vercel.app/privacy.html"><strong>🔒 سياسة الخصوصية</strong></a>
</p>

</div>

---

## 🌐 About Siyaj | عن تطبيق سياج

**Siyaj (تطبيق سياج للأمن السيبراني)** is an all-in-one Android and Web security suite designed to act as a **Personal SOC** in your pocket. Built with **Flutter, Kotlin, Firebase, and Cloudflare Workers & D1 SQL**, Siyaj protects users against phishing links, malicious files, data breaches, spam/scam callers, and unauthorized tracking.

**تطبيق سياج** هو منظومة أمن سيبراني متكاملة لهواتف الأندرويد والويب، تجمع بين فحص الروابط والملفات، غرفة العزل السحابية، كاشف هوية الأرقام المدعوم بقاعدة بيانات SQL، كشف تسريبات البريد وكلمات المرور، درع التخفي والهوية، والمساعد السيبراني الذكي **Siyaj AI**.

---

## 🚀 Core Security Modules | المميزات والقدرات الأمنية

| Module | Capability (English) | الوظيفة (بالعربية) |
| :--- | :--- | :--- |
| 🔍 **Link & File Scanner** | Real-time phishing detection, VirusTotal lookup, SHA-256 analysis & double-extension trap detection (e.g. `.pdf.apk`). | فحص الروابط والملفات، ربط مباشر مع VirusTotal، وكشف حيل الامتداد المزدوج والملفات الضارة. |
| 🧪 **Zero-Click Safe View** | Cloud sandbox that follows hidden redirects, flags login/OTP forms, detects anti-bot walls & captures safe previews. | غرفة عزل سحابية تفحص الرابط وتكشف التحويلات الخفية وصفحات التصيد دون فتحه على جهازك. |
| 📞 **Caller ID (SQL)** | Fast phone number lookup powered by Cloudflare D1 SQL showing carrier, country, community tags & scam alerts. | كاشف هوية الأرقام المدعوم بقاعدة بيانات SQL لمعرفة الشبكة والدولة والأسماء المسجلة وبلاغات الاحتيال. |
| 🕵️ **Stealth & Alias** | Active defense **Canary Traps** with visitor telemetry + dual-provider **Temp Mail** & quick random alias generator. | **درع التخفي والهوية:** روابط الطُعم لكشف المتطفلين مع إيميل مؤقت متجدد ومولّد هوية عشوائية. |
| 🔓 **Breach Monitor** | Email leak inspection (XposedOrNot) and local SHA-1 `k-Anonymity` password breach checking (HIBP). | كشف تسريبات البريد الإلكتروني وفحص كلمات المرور محلياً بتقنية `k-Anonymity` دون إرسالها. |
| 🛡️ **Privacy Shield** | System-level anti-screenshot/recording (`FLAG_SECURE`), Clipboard Hijack Lock & suspicious link alerts. | حماية الشاشة من التصوير والتسجيل (`FLAG_SECURE`)، قفل الحافظة ضد التبديل، وتنبيهات الروابط الفورية. |
| 🤖 **Siyaj AI Assistant** | Deep cyber analysis for links, messages & attachments with a built-in Incident Emergency Checklist. | مساعد سيبراني ذكي لتحليل الرسائل والروابط والملفات مع قائمة طوارئ الحوادث الفورية. |

---

## 📦 Download & Integrity Verification | التحميل والتحقق الأمني

Always verify the official APK checksum before installing:

| Field | Value |
| :--- | :--- |
| **Release Version** | `v2.1.0` (`2.1.0+4` / Build 4) |
| **APK Filename** | `siyaj-release.apk` |
| **File Size** | `72 MB` |
| **SHA-256 Checksum** | `e549c787b72642b6c27f8caf9add057e75b3385cfbe502e0b1987d68648e2042` |

**Verify on Windows (PowerShell):**
```powershell
Get-FileHash .\siyaj-release.apk -Algorithm SHA256
```

**Verify on Linux / macOS:**
```bash
sha256sum siyaj-release.apk
```

---

## 🏗️ Tech Stack & Security Architecture

* **Mobile App:** Flutter & Kotlin (Android Native Services, `FLAG_SECURE`, Intent Handling)
* **Backend & Edge Proxy:** Cloudflare Workers (Firebase JWT Verification, Rate Limiting, Safe View Engine)
* **Database:** Cloudflare D1 (SQL) & Firebase Firestore
* **Threat Intelligence:** VirusTotal API, XposedOrNot, HIBP Pwned Passwords (`k-Anonymity`)

---

## 👨‍💻 Developer & Official Links

Developed and maintained by **Ahmed Khalfallah (Ahmed Alkelany)** — *Tier 1 SOC Analyst & Cybersecurity Specialist*.

* 🌐 **Siyaj Official Website:** [https://siyaj-site.vercel.app](https://siyaj-site.vercel.app)
* 💼 **Developer Portfolio:** [https://ahmed-khalfallah.vercel.app](https://ahmed-khalfallah.vercel.app)
* 🔗 **LinkedIn:** [linkedin.com/in/ahmed-alkelany](https://www.linkedin.com/in/ahmed-alkelany)

---

<div align="center">
  <sub>© Siyaj Cybersecurity Suite — Built for practical digital defense.</sub>
</div>
