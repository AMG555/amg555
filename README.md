<div align="center">

<!-- ═══════════════════════════════════════════════════════════ -->
<!--           AMAL GEORGE (AMG555) — PROFILE README            -->
<!-- ═══════════════════════════════════════════════════════════ -->

<a href="https://github.com/AMG555">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=2600&pause=1100&color=38BDF8&center=true&vCenter=true&width=760&lines=Amal+George+%C2%B7+Full-Stack+Product+Engineer;Web+%C2%B7+Mobile+%C2%B7+Backend+%C2%B7+Deployment;Open+for+Roles" alt="Typing SVG Banner" />
</a>

<p align="center">
  <b>Full-Stack Product Engineer</b><br>
  <sub>Web · Mobile · Backend · Deployment</sub>
</p>

<p align="center">
  <i>"I build and run software products end to end: web, mobile, backend, and deployment. Open for full-stack or backend roles at product teams and startups."</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amal-george-740036320"><img src="https://img.shields.io/badge/LinkedIn-Amal_George-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://amalgeorge.pages.dev"><img src="https://img.shields.io/badge/Portfolio-amalgeorge.pages.dev-0284C7?style=flat-square&logo=cloudflare&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:amgt503@gmail.com"><img src="https://img.shields.io/badge/Email-amgt503%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://dormico.in"><img src="https://img.shields.io/badge/Featured-Dormico.in-f59e0b?style=flat-square&logo=google-chrome&logoColor=white" alt="Dormico" /></a>
  <a href="https://github.com/AMG555/VoxForge"><img src="https://img.shields.io/badge/Rust-VoxForge-orange?style=flat-square&logo=rust&logoColor=white" alt="VoxForge" /></a>
  <a href="https://github.com/AMG555/smart-dustbin"><img src="https://img.shields.io/badge/Hardware-Smart_Bin-10b981?style=flat-square&logo=raspberrypi&logoColor=white" alt="Smart Bin" /></a>
</p>

</div>

---

### ◈ What I Build

<table width="100%">
<tr>
<td width="50%" valign="top">

`🏢 WEB & MOBILE APPS`  
**Web · Mobile · Deployment**  
End-to-end web and Android apps built with Next.js, React Native (Expo), TypeScript, and Tailwind CSS.

</td>
<td width="50%" valign="top">

`🗄️ BACKEND & DATABASES`  
**APIs · PostgreSQL · Supabase RLS**  
APIs and databases using Node.js, Python (FastAPI), PostgreSQL, Supabase Row-Level Security, and Redis.

</td>
</tr>
<tr>
<td width="50%" valign="top">

`⚙️ RUST & SELF-HOSTED APIS`  
**Axum · Hardware Detection · Auth**  
Self-hosted text-to-speech server in Rust exposing multiple speech engines behind an OpenAI-compatible API with rate limiting.

</td>
<td width="50%" valign="top">

`📷 COMPUTER VISION & RASPBERRY PI`  
**YOLO · OpenCV · Offline Sorting**  
Offline waste-sorting project running YOLOv11 and OpenCV on Raspberry Pi with servo motor control.

</td>
</tr>
</table>

---

### ◈ Selected Work

<br/>

<!-- ── PROJECT 1: DORMICO (FLAGSHIP) ── -->

<table width="100%">
<tr>
<td colspan="2">
  <div align="left">
    <h3>✦ 01. Dormico — Hostel & PG Management Software</h3>
  </div>
  <p><b>A subscription-based SaaS that helps hostel and PG owners manage tenants, rooms, and rent. I designed, built, deployed, and maintain it on my own, including the website, Android app, and database.</b></p>
  <div>
    <a href="https://dormico.in"><img src="https://img.shields.io/badge/Status-Live_Product-10b981?style=flat-square&logo=google-chrome&logoColor=white" alt="Live Product" /></a>
    <img src="https://img.shields.io/badge/Traction-40%2B_Hostels_Onboarded-38bdf8?style=flat-square" alt="40+ Hostels Onboarded" />
    <img src="https://img.shields.io/badge/Platform-Web_%2B_Android-f59e0b?style=flat-square&logo=android&logoColor=white" alt="Web and Android" />
    <img src="https://img.shields.io/badge/Source-Private_(Commercial)-475569?style=flat-square" alt="Commercial Source" />
  </div>
</td>
</tr>
<tr>
<td width="55%" valign="top">

<h4>What It Does</h4>

- **Multi-Property Management:** Manages multiple hostels from one account, with separate data for each property.
- **Occupancy Tracking:** Tracks tenants, rooms, and bed availability.
- **Rent & Expenses:** Records rent payments, dues, expenses, and issues digital receipts.
- **Tenant KYC:** Lets tenants complete KYC through a shared WhatsApp link.
- **Staff Permissions:** Restricts staff access to specific properties.

```
Next.js Web App & React Native Android App
               │
               ▼
┌──────────────────────────────────────────┐
│       Supabase (Auth + PostgreSQL)       │
│   Row-Level Security per Owner/Property  │
├────────────────────┬─────────────────────┤
│ Rooms, Beds &      │ Rent, Dues,         │
│ Staff Access       │ Receipts & WhatsApp │
│                    │ Tenant KYC          │
└────────────────────┴─────────────────────┘
```

</td>
<td width="45%" valign="top">

<h4>How It's Built</h4>

- **Web App:** Next.js, Tailwind CSS
- **Android App:** React Native (Expo)
- **Database & Auth:** Supabase (PostgreSQL) with Row-Level Security so each owner only sees their own data
- **Access & Onboarding:** Property-scoped staff permissions and WhatsApp-shared KYC links

<br/>

<div align="center">
  <a href="https://dormico.in"><b>🔗 Visit dormico.in →</b></a><br>
  <sub><i>Commercial product. Source code is private.</i></sub>
</div>

</td>
</tr>
</table>

<br/>

<!-- ── PROJECT 2 & 3: VOXFORGE & SMART BIN ── -->

<table width="100%">
<tr>
<td width="50%" valign="top">

<h3>✦ 02. VoxForge</h3>
<b>Text-to-Speech Server (Rust)</b>

<p>
  <a href="https://github.com/AMG555/VoxForge/releases"><img src="https://img.shields.io/github/v/release/AMG555/VoxForge?style=flat-square&label=Release&color=f59e0b" alt="VoxForge Latest Release" /></a>
  <a href="https://github.com/AMG555/VoxForge/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/AMG555/VoxForge/ci.yml?style=flat-square&label=CI" alt="VoxForge CI Status" /></a>
  <a href="https://github.com/AMG555/VoxForge"><img src="https://img.shields.io/badge/Repo-AMG555%2FVoxForge-blue?style=flat-square&logo=github&logoColor=white" alt="VoxForge Repo" /></a>
</p>

A self-hosted text-to-speech server written in Rust.

- **Unified API:** Puts multiple TTS engines behind one API, including an OpenAI-compatible endpoint.
- **Hardware Detection:** Detects available CPU and GPU hardware and chooses a suitable engine.
- **API Controls:** Includes rate limiting and API permissions.

```
Client App (API / OpenAI-Compatible)
               │
               ▼
┌──────────────────────────────────────────┐
│          VOXFORGE SERVER (RUST)          │
│     Rate Limiting & API Permissions      │
├────────────────────┬─────────────────────┤
│ CPU / GPU Hardware │   TTS Engine        │
│ Detection          │   Selection         │
└────────────────────┴─────────────────────┘
```

**Stack:** `Rust` · `Axum` · `React` · `TypeScript` · `Docker` · `SQLite` · `PostgreSQL`

<br/>

<div align="center">
  <a href="https://github.com/AMG555/VoxForge"><b>View VoxForge Repository →</b></a>
</div>

</td>
<td width="50%" valign="top">

<h3>✦ 03. Smart Bin</h3>
<b>AI Waste Sorter</b>

<p>
  <a href="https://github.com/AMG555/smart-dustbin"><img src="https://img.shields.io/badge/Runs-Fully_Offline-10b981?style=flat-square" alt="Runs Fully Offline" /></a>
  <a href="https://github.com/AMG555/smart-dustbin"><img src="https://img.shields.io/badge/Repo-AMG555%2Fsmart--dustbin-blue?style=flat-square&logo=github&logoColor=white" alt="Smart Bin Repo" /></a>
</p>

An offline waste-sorting bin powered by a YOLOv11 model on a Raspberry Pi.

- **Classification:** Identifies plastic, metal, paper, and glass locally using YOLOv11 and OpenCV.
- **Sorting:** Directs items into compartments using servo motors.
- **Status:** About 75% accuracy; improving the dataset is the next step.

```
Camera Input ──► Raspberry Pi (OpenCV)
                        │
                        ▼
┌──────────────────────────────────────────┐
│           YOLOv11 (Offline)              │
│   [Plastic]   [Metal]   [Paper]  [Glass] │
└───────────────────────┬──────────────────┘
                        ▼
              Servo Sorting Mechanism
```

**Stack:** `Python` · `YOLOv11` · `OpenCV` · `Raspberry Pi`

<br/>

<div align="center">
  <a href="https://github.com/AMG555/smart-dustbin"><b>View Smart Bin Repository →</b></a>
</div>

</td>
</tr>
</table>

---

### ◈ Skills

<table width="100%">
<tr>
<td width="25%" valign="top">

**Frontend**
- React
- Next.js
- React Native
- TypeScript
- Tailwind CSS

</td>
<td width="25%" valign="top">

**Backend**
- Node.js
- Python (FastAPI)
- PostgreSQL
- Supabase
- Redis
- Rust (Axum)

</td>
<td width="25%" valign="top">

**Tools**
- Git
- Docker
- CI/CD
- Cloudflare
- Linux

</td>
<td width="25%" valign="top">

**Other**
- Computer vision (YOLO, OpenCV)
- Raspberry Pi
- Using AI tools to build faster

</td>
</tr>
</table>

---

### ◈ Contact

<p align="center">
  <b>Open for full-time roles and freelance work. Email me at <a href="mailto:amgt503@gmail.com">amgt503@gmail.com</a>.</b>
</p>

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-AMG555-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AMG555)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Amal_George-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amal-george-740036320)
[![Portfolio](https://img.shields.io/badge/Portfolio-amalgeorge.pages.dev-0284C7?style=for-the-badge&logo=cloudflare&logoColor=white)](https://amalgeorge.pages.dev)
[![Email](https://img.shields.io/badge/Email-amgt503%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amgt503@gmail.com)
[![Dormico](https://img.shields.io/badge/Product-Dormico.in-D97706?style=for-the-badge&logo=google-chrome&logoColor=white)](https://dormico.in)

</div>

<br/>

<div align="center">
  <sub>Built & maintained by Amal George · AMG555</sub>
</div>
