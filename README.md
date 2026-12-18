<div align="center">

<img src="banner.png" alt="Velqur — Independent Indian Software Studio Banner" width="100%" />

<br />

<img src="logo.png" alt="Velqur Official Emblem" width="76" height="76" />

# 🔷 Velqur — Independent Indian Software Studio

**Privacy-first mobile communication software and 100% client-side browser utilities — engineered without bloat in India.**

[![Studio HQ](https://img.shields.io/badge/Studio%20HQ-velqur.in-090D16?style=for-the-badge&logo=googlechrome&logoColor=93C5FD)](https://velqur.in/)
[![Haal Chaal App](https://img.shields.io/github/v/release/Velqur/haalchaal-apk?label=Haal%20Chaal%20APK&color=00A859&style=for-the-badge)](https://haalchaal.velqur.in/)
[![Web Tools Hub](https://img.shields.io/badge/Web%20Tools-tools.velqur.in-4F46E5?style=for-the-badge)](https://tools.velqur.in/)
[![Production API](https://img.shields.io/badge/Cloud%20API-api.velqur.in-0284C7?style=for-the-badge)](https://velqur.in/about.html)
[![HTTPS](https://img.shields.io/badge/SSL-Enforced%20HTTPS-10B981?style=for-the-badge)](https://velqur.in/)

**[🏛️ Studio HQ](https://velqur.in/)** · **[💬 Haal Chaal App](https://haalchaal.velqur.in/)** · **[🧰 Web Tools Hub](https://tools.velqur.in/)** · **[📖 Manifesto & About](https://velqur.in/about.html)** · **[🛡️ Privacy Center](https://velqur.in/privacy.html)** · **[⚖️ Terms](https://velqur.in/terms.html)**

</div>

---

## 🧭 About Velqur

**Velqur (`velqur.in`)** is an independent Indian software engineering studio founded by **Ankit Shrivastav** in **Unchahar, Raebareli, Uttar Pradesh, India**. We design and ship focused, high-performance digital products built around four non-negotiable engineering principles:

1. **Real-Network Resilience:** Built for everyday Indian 5G, 4G, 3G, and Wi-Fi handovers — offline-first FIFO queues, 0ms local disk caches, and encrypted relay fallbacks.
2. **Privacy by Architecture:** Zero third-party ad SDKs inside our mobile app, DTLS-SRTP encrypted calling, OTP-verified recovery security, and 100% browser-local execution across our web utilities.
3. **Clean Multi-Subdomain Isolation:** Dedicated domains for our Studio HQ, flagship mobile app portal, client-side web tools, real-time API, and encrypted TURN media relay.
4. **Zero-Maintenance Transparency:** Public signed Android releases on GitHub, live cross-domain release & tool-registry synchronization, and direct founder support.

---

## 🏗️ Multi-Subdomain Ecosystem & Repositories

| Live Endpoint | Division | Repository / Node | Responsibility |
| :--- | :--- | :--- | :--- |
| **[`velqur.in`](https://velqur.in/)** | **Studio Headquarters** | [`Velqur/velqur-official`](https://github.com/Velqur/velqur-official) | Official company identity, interactive subdomain topology, engineering manifesto (`about.html`), and print-ready legal trust center (`privacy.html`, `terms.html`). |
| **[`haalchaal.velqur.in`](https://haalchaal.velqur.in/)** | **Flagship App Portal** | [`Velqur/haalchaal-portal`](https://github.com/Velqur/haalchaal-portal) | Dedicated Haal Chaal landing page, 3D interactive phone simulator, Android specs matrix, email brand icon CDN, and live APK download hub. |
| **[`GitHub Releases`](https://github.com/Velqur/haalchaal-apk/releases/latest)** | **Android Distribution** | [`Velqur/haalchaal-apk`](https://github.com/Velqur/haalchaal-apk) | Signed `arm64-v8a` Android APK releases with automated README & cross-site changelog sync. |
| **[`tools.velqur.in`](https://tools.velqur.in/)** | **Browser Web Lab** | [`Velqur/velqur-tools`](https://github.com/Velqur/velqur-tools) | 6 free, zero-signup, 100% client-side web utilities backed by `tools-registry.json`. |
| **`api.velqur.in`** & **`turn.velqur.in`** | **Real-Time Cloud Core** | AWS EC2 Production Node | HTTPS REST & Socket.IO real-time messaging, verified email OTP security (`security@velqur.in`), and encrypted `TURNS` (`5349/TLS`) WebRTC relay. |

---

## 💬 Flagship Product — Haal Chaal ([`haalchaal.velqur.in`](https://haalchaal.velqur.in/))

**Haal Chaal** is India's fast, private Android messaging and HD calling app engineered with Flutter, native Android Kotlin bridges, Node.js, Socket.IO, MongoDB, and Unified-Plan WebRTC:

- **Offline-First Messaging & In-Bubble Media Uploads:** Persistent FIFO outbox with idempotent deduplication, 0ms local disk media cache, swipe-to-reply, interactive polls, and WhatsApp-style circular upload progress rings with Cancel & 1-Tap Retry.
- **Thermal-Cool HD Voice & Video Calls:** Adaptive 24fps WebRTC video over encrypted `turns:turn.velqur.in:5349`, GPU Portrait Face Glow presets, receiver loudspeaker lock, strict single-call guard, and ultra-low network audio-priority fallback.
- **Verified Account Security:** 6-digit OTP email verification from `security@velqur.in`, live Verified badges synced across Profile & Settings, password re-auth email changes, 365-day sliding refresh sessions, and strict multi-account local cache isolation.
- **Native Android Craft:** 3-tier notification inline reply, Missed Call alerts with Call Back, native System Share Sheet, 24-hour contacts-only Status stories with swipe-up gallery drawer, custom photo wallpapers, universal Dark/Light mode, and built-in offline Classic Ludo & Retro Snake mini-games.

---

## 🧰 Browser-Native Web Utilities ([`tools.velqur.in`](https://tools.velqur.in/))

Every utility executes **100% locally inside your browser tab** — zero logins, zero watermarks, and zero remote logging of sensitive inputs:

| Utility | Live URL | Highlights |
| :--- | :--- | :--- |
| **📲 UPI & Branded QR Studio** | [`/qr-studio`](https://tools.velqur.in/qr-studio) | Official NPCI `upi://pay` QRs (GPay, PhonePe, Paytm, BHIM), custom shop logo upload, dual-tone gradients, Wi-Fi, WhatsApp, vCard 3.0 & Email QRs, WCAG scannability contrast guard, HD PNG, Vector SVG & Printable Shop Standees. |
| **🔐 Dev & Security Workbench** | [`/dev-utils`](https://tools.velqur.in/dev-utils) | **6-in-1:** Web Crypto CSPRNG Password, Passphrase & UUID/API-Key Vault, JSON Formatter/Validator/Key Sorter, Offline JWT Inspector (IST/UTC), UTF-8 Base64 & SHA-256/384/512 Checksum Verifier, Unix Epoch & Regex Tester, and Word/9-Case Studio. |
| **💻 Terminal & SSH Center** | [`/ssh-tools`](https://tools.velqur.in/ssh-tools) | **250+ verified commands** across 26 categories (Linux, SSH, Docker, Kubernetes, PM2, Nginx/SSL, Git, systemd, UFW, MySQL, PostgreSQL, MongoDB, Redis) + Live SSH/Rsync/Tunnel Builder, Visual Chmod Calculator & `.sh` bookmark export. |
| **🤖 AI Prompt Dispenser & Lab** | [`/ai-prompts`](https://tools.velqur.in/ai-prompts) | **6 specialized engines** (DaVinci/Midjourney 8K, Fliki/Reels, Canva Pro, ChatGPT/Gemini/Claude, Code Architect, SEO & YouTube) with Prose/Markdown/XML modes, Hinglish/Hindi options, live Quality Score & local favorites. |
| **📈 Crypto Futures & Indian SIP / SWP** | [`/crypto-calculator`](https://tools.velqur.in/crypto-calculator) | Live **Binance 24h prices** + USD/INR sync, isolated 1–125x leverage PnL, liquidation, exact breakeven, Risk:Reward & 30% VDA estimate + Indian Monthly SIP, Annual Step-Up SIP, Lumpsum & SWP income with 6% inflation, LTCG & `.csv` export. |
| **🧊 3D Rubik's Cube Camera Solver** | [`/speedcube`](https://tools.velqur.in/speedcube) | Live **3×3 camera color scanner**, spin-locked Three.js WebGL cube, 6 Face-Snap views, 2D Net map, non-blocking Kociemba Web Worker solver (~20 moves), plain-English coaching, live CFOP 3D demos & WCA Ao5 timer. |

---

## ✨ What Powers `velqur.in` (This Repository)

- **Obsidian-Platinum & Crystalline Sapphire Visual System:** Unified Light & Dark theme engine (`hc_theme`) synced across all Velqur subdomains with revolving conic prism border-beams and an interactive silver-sapphire constellation canvas.
- **Zero-Maintenance Ecosystem Auto-Sync:** Automatically fetches the latest Haal Chaal release tag & signed APK link from [`Velqur/haalchaal-apk`](https://github.com/Velqur/haalchaal-apk/releases/latest) and dynamically syncs newly added web utilities from [`tools.velqur.in/tools-registry.json`](https://tools.velqur.in/tools-registry.json).
- **Interactive Manifesto & 4-Layer Architecture Inspector (`about.html`):** Deep technical breakdown across Mobile/Kotlin, WebRTC/Coturn, Node/Socket.IO Cloud, and Client-Side Web Lab layers.
- **Executive A4 Corporate Print-Ready Legal Center (`privacy.html` & `terms.html`):** Full sticky-TOC compliance pages featuring custom `@media print` stylesheets that export crisp corporate-letterhead PDFs in a single click.
- **Technical SEO & Crawler Hygiene:** Crawler-safe hydration (zero splash blocking for Googlebot/Bingbot), rich JSON-LD `@graph` structured data (`WebSite`, `Organization`, `Person`, `SoftwareApplication`, `ItemList`, `FAQPage`), `sitemap.xml`, `robots.txt`, and `ads.txt`.

---

## 📂 Repository Structure

```text
velqur-official/
├── index.html          # Velqur Studio HQ (Topology, 3D Flagship Stage & Auto-Synced Tools)
├── about.html          # Engineering Manifesto, 4-Layer Architecture Inspector & Founder Dossier
├── privacy.html        # Privacy Policy & Trust Center (A4 Print/PDF Ready)
├── terms.html          # Official Terms of Service (A4 Print/PDF Ready)
├── logo.png            # Official Velqur crystalline V-Prism emblem & favicon
├── banner.png          # Velqur Studio brand banner
├── icon.png            # Haal Chaal app emblem (Flagship showcase)
├── ads.txt             # Verified publisher authorization
├── robots.txt          # Search engine crawling rules
├── sitemap.xml         # Canonical Studio HQ sitemap
├── CNAME               # Custom domain binding (velqur.in)
├── public/             # Static public web assets
└── portfolio-assets/   # Showcase & portfolio media assets
```

---

## 🚀 Local Preview

```bash
git clone https://github.com/Velqur/velqur-official.git
cd velqur-official
python3 -m http.server 8000
# Open http://localhost:8000
```

---

## 👤 Founder, Support & Security

- **Founder & Principal Systems Architect:** **Ankit Shrivastav** *(Unchahar, Raebareli, Uttar Pradesh, India)*
- **Customer Support & Legal Inquiries:** [customerservice@velqur.in](mailto:customerservice@velqur.in)
- **Automated Account Security & OTP Sender:** `Haal Chaal Security <security@velqur.in>`
- **Official Profiles:** [GitHub (`@Velqur`)](https://github.com/Velqur) · [LinkedIn](https://www.linkedin.com/company/velqur)

---

<div align="center">

© 2026 **Velqur** · Engineered independently in India · **[velqur.in](https://velqur.in/)**

</div>
