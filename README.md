# Hi, I'm Rakshan Kumar 👋

**3rd-year B.Tech Information Technology @ MIT Manipal · Full-stack & security-focused developer**

I build and ship complete products: end-to-end encrypted communication over WebRTC, full-stack platforms with background jobs and delivery tracking, and the self-hosted infrastructure they run on (Docker, Google Cloud, Cloudflare Tunnel).

**Open to software engineering and security internships.** Reach me at [rakshankaveri@gmail.com](mailto:rakshankaveri@gmail.com).

![Rakshan Kumar banner](rakshan-kumar-github-banner.png)

## ⭐ Featured projects

### 🔐 [Private Share](https://github.com/Rakshan-kaveri/private-share) · [Live demo ↗](https://share.rakzu.xyz)

End-to-end encrypted voice/video calls, screen sharing with audio, and file transfer (up to 1 GB) between two browsers. The server only signs people in and relays signalling; media and files travel device to device.

- **Cryptography:** per-browser ECDSA P-256 identity keys (non-extractable), fresh ECDH P-256 + HKDF per call, AES-256-GCM per file with per-chunk authentication and a signed SHA-256 manifest, 12-digit safety code to detect MITM
- **Engineering:** zero runtime dependencies on the server, 27 end-to-end Playwright tests across desktop and phone browsers, hardened Docker container + coturn TURN relay with time-limited HMAC credentials
- **Deployment:** self-hosted on a Google Cloud VM behind Cloudflare Tunnel

`JavaScript` `Node.js` `WebRTC` `Web Crypto API` `WebSockets` `Docker` `Playwright`

### 🌦️ [SkyCast](https://github.com/Rakshan-kaveri/weather) · [Live demo ↗](https://weather.rakzu.xyz)

Live weather maps, alerts and daily reports by email and SMS.

Full-stack weather platform: interactive map with 8 live layers (satellite, radar, wind, cyclone tracks), personal forecasts, weather alerts, and scheduled daily reports by **email and SMS in English, Kannada and Hindi**, including an SMS-only farmer mode for rural users.

- Background worker (node-cron) for scheduled reports, hourly alert rules and 30-minute severe-weather checks (IMD rainfall thresholds, live GDACS cyclone feed)
- Signed delivery webhooks (Resend, SMS gateway) track delivered / opened / bounced for every report
- Admin control room: users, last sign-in location, subscription and delivery status, one-click resend
- Google OAuth sign-in, installable PWA with offline forecast

`TypeScript` `Next.js 15` `React 19` `PostgreSQL` `Prisma` `NextAuth` `Leaflet` `Tailwind CSS`

### 📝 [TakeNote](https://github.com/Rakshan-kaveri/takenote-app) · [Download ↗](https://github.com/Rakshan-kaveri/takenote-app/releases/latest)

Free study app for Windows, Mac, Linux and Android: write notes over lecture slides on a tablet, read the same notes on any device, then fade the slides away and test yourself.

[![The same lecture slide with the same handwritten notes on a laptop and a tablet](https://raw.githubusercontent.com/Rakshan-kaveri/takenote-app/main/docs/sync.png)](https://github.com/Rakshan-kaveri/takenote-app)

- Opens PDF, PowerPoint and Word files, or starts from lined, grid, dots or Cornell paper
- Stylus pressure with palm rejection, bright highlighters, your own colours, voice notes, pictures and video on the page
- **Cross-platform reading:** the same pages, handwriting and pictures on every system, offline too, and as a PDF in Google Drive on devices without the app
- Two-way sync between tablet and laptop through the student's own Google Drive, working offline and keeping both versions if they clash
- Class folders with the date and time filled in, and export to PDF or PowerPoint
- One JavaScript codebase packaged with Tauri (Rust) and Capacitor, built and opened on all four systems by GitHub Actions

`JavaScript` `Tauri` `Rust` `Capacitor` `PDF.js` `Google Drive API` `GitHub Actions`

## 🧩 Browser extensions

| Extension | What it does | Stack |
| --- | --- | --- |
| [ChatBinder](https://github.com/Rakshan-kaveri/ChatBinder) · [Chrome Web Store ↗](https://chromewebstore.google.com/detail/chatbinder-save-ai-chats/picnppadgkhebdkohmmoljampbeckmec) | Saves ChatGPT, Claude, Gemini and DeepSeek chats as PDF, Word (.docx), Markdown, HTML, JSON or PNG, and downloads any code block in a reply as a ready-to-run source file. Free and unlimited, no account | JavaScript, Chrome Extensions (MV3) |
| [ChatShift](https://github.com/Rakshan-kaveri/chatshift) · [Chrome Web Store ↗](https://chromewebstore.google.com/detail/chatshift-%E2%80%93-transfer-ai-c/hpambomkgjjoomekenfajhnnmbicdnag) | When one AI hits its usage limit, moves the chat to another AI or account: builds a handoff prompt that fits, opens the new chat and fills the message box. Also exports chats to Markdown, PDF or a ZIP with code files. Works on 10 AI sites, fully local | JavaScript, Chrome Extensions (MV3) |
| [Playback Pace](https://github.com/Rakshan-kaveri/playback-pace) | Playback speed (0.25×–5×) for YouTube, Netflix and JioHotstar, plus forced video quality, a YouTube "Skip sponsor" button (SponsorBlock) and auto-skip for intros and recaps. End-to-end tested in Chrome | JavaScript, Chrome Extensions (MV3), Puppeteer |

## 🔌 Embedded & IoT

| Project | What it is | Stack |
| --- | --- | --- |
| [AquaTank](https://github.com/Rakshan-kaveri/AquaTank) | Automatic water-tank pump control for a 3-floor house: a roof ESP32 with ultrasonic sensors measures two tanks, a ground-floor ESP32 presses the existing pump switch with servos (no mains wiring touched), and an Android app shows live levels, flow graphs and alerts | ESP32, Arduino C++, Kotlin, Jetpack Compose |
| [VoiceBit](https://github.com/Rakshan-kaveri/VoiceBit) | Fully on-device TinyML voice control: an INT8 1D-CNN (1,974 parameters, 91.8% validation accuracy) recognises 5 motion commands on an ESP32, with output on LEDs or an LPC1768 board's LCD over UART. No cloud | ESP32, Edge Impulse, TensorFlow Lite Micro, LPC1768, Embedded C |
| [ESP32 WiFi Range Test](https://github.com/Rakshan-kaveri/ESP32-WiFi-Range-Test) | Carry an ESP32 floor to floor and see live signal strength, quality rating and per-floor averages on a phone web page, the Serial Monitor or the onboard LED | ESP32, Arduino C++ |

## 📂 More on GitHub

| Project | What it is | Stack |
| --- | --- | --- |
| [StreamVault](https://github.com/Rakshan-kaveri/StreamVault) · [Live demo ↗](https://stream.rakzu.xyz) | Netflix-style streaming platform with Google sign-in; videos in Cloudflare R2 with direct browser uploads and signed-link streaming, so a free-tier VM only runs the API; admin dashboard with per-user watch history and per-video stats | Java 21, Spring Boot, PostgreSQL, React, TypeScript, Cloudflare R2, Google OAuth, FFmpeg, Docker |
| [Hotel Management System](https://github.com/Rakshan-kaveri/Hotel-Management-System) | Desktop app for rooms, bookings, services and checkout, backed by MySQL | Java, JavaFX, JDBC, MySQL, Maven |

## 🧰 Tech stack

- **Languages:** JavaScript, TypeScript, Java, Python, C/C++, SQL
- **Web:** React, Next.js, Node.js, Express, Tailwind CSS, WebRTC, WebSockets
- **Data:** PostgreSQL, MySQL, Prisma
- **Security:** Web Crypto API (ECDH, ECDSA, AES-GCM, HKDF), OAuth 2.0, TURN/STUN
- **Embedded & mobile:** ESP32, LPC1768, Arduino, TinyML (Edge Impulse), Kotlin, Jetpack Compose
- **Infra & tools:** Docker, Linux, Nginx, Google Cloud, Cloudflare Tunnel, Git, Playwright, Postman

## 🤝 Connect

<p align="left">
  <a href="https://www.linkedin.com/in/rakshan-k-kumar/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://rakshan-kaveri.github.io/" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-Visit-00C7B7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="mailto:rakshankaveri@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>
