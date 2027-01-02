<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A2540,50:0E3A5D,100:155E8A&height=180&section=header&text=Prasad%20Ghanwat&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Trainee%20Forward%20Deployed%20Engineer%20%7C%20Full%20Stack%20Developer&descSize=20&descAlignY=58" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&duration=2600&pause=900&color=38BDF8&center=true&vCenter=true&width=900&lines=Trainee+Forward+Deployed+Engineer;Builder+of+LinkToEpub+%E2%80%94+408+websites+supported;Java+%7C+Python+%7C+React+%7C+Node.js;I+ship+products+people+actually+use" alt="Typing SVG" />

![B.Tech CSE](https://img.shields.io/badge/B.Tech_CSE--SE-ADYPU_Pune_2026-0A2540?style=flat-square&logo=graduation-cap&logoColor=white)
![CGPA](https://img.shields.io/badge/CGPA-7.56%2F10-155E8A?style=flat-square)
![Location](https://img.shields.io/badge/Location-Pune%2C_India-38BDF8?style=flat-square&logo=googlemaps&logoColor=white)

[![LinkToEpub](https://img.shields.io/badge/LinkToEpub-Live_Site-0A2540?style=for-the-badge&logo=bookstack&logoColor=white)](https://linktoepub.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prasad-ghanwat-796a58251/)
[![YouTube](https://img.shields.io/badge/Webtoon_Audio-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@webtoonaudio)

![Profile Views](https://komarev.com/ghpvc/?username=rasadonly&color=155E8A&style=flat-square&label=Profile+Views)
![Stars](https://img.shields.io/github/stars/rasadonly?style=flat-square&color=38BDF8&label=Stars)

</div>

---

## About Me

I'm Prasad Ghanwat, a software engineer based in Pune. I graduated in 2026 with a B.Tech in Computer Science (Software Engineering) from Ajeenkya DY Patil University, and I'm now working as a **Forward Deployed Engineer trainee**, building software with the team and learning how enterprise systems work in practice.

Outside work, I built and run **[LinkToEpub](https://linktoepub.com)** — it converts web novels into EPUB files for e-readers, supports **408 websites**, and holds **56,000+ books** in its community library, with real use every day. I handle all of it myself: frontend, backend, the parser for each site, and deployment. Keeping a live product running has taught me more than any course did.

My path so far: **SK Bit** (Oct 2025–Mar 2026) — built an auto-garage website with online appointment booking; **Nirvaa** (Mar–Jun 2026) — SQL and cloud deployment work; **current role** (Dec 2026–present) — React and MongoDB in a Forward Deployed Engineer traineeship.

---

## Tech Stack

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## Featured Projects

### 📚 [LinkToEpub](https://linktoepub.com) — Web Novel to EPUB Converter

> Paste a novel link, get a clean EPUB for your e-reader. Live product with daily users.

| Attribute | Detail |
| --- | --- |
| **Coverage** | 408 supported websites, each with its own parser |
| **Library** | 56,000+ books in the community library |
| **Stack** | React · Node.js · PostgreSQL (Supabase) · Heroku |
| **Hard parts** | Anti-bot walls, per-site parsing, job queues, keeping 408 parsers alive as sites change |

### 🎧 [Webtoon Audio](https://www.youtube.com/@webtoonaudio) — Audiobook Pipeline

> An automated pipeline that turns EPUBs into narrated 10-hour audiobook videos.

| Attribute | Detail |
| --- | --- |
| **Pipeline** | Chapter cleanup → AI narration (Kokoro) → chapter art (FLUX) → karaoke subtitles → upload |
| **Catalog** | Multiple complete series published, 235+ subscribers and growing |
| **Runs on** | Hugging Face Space, fully checkpointed per part |

### 🎙️ [Self-Hosted Neural TTS](https://tts-b-prasads-projects-70fca4c8.vercel.app) — Live on Vercel

> Got a full neural text-to-speech engine running live on Vercel — a frontend-first platform where TTS normally doesn't fit. **No separate backend server needed:** the voice model runs inside the deployment itself. Other TTS sites make you wait while models load; this one generates a paragraph of speech in about 3 seconds. Try it: [tts-b on Vercel](https://tts-b-prasads-projects-70fca4c8.vercel.app) — now with WAV download

| Attribute | Detail |
| --- | --- |
| **Engine** | Piper neural TTS (ONNX) + phonemizer, pure Node.js server |
| **Extra** | Emotion detection (DistilRoBERTa ONNX) so narration matches the mood of the text |
| **Trick** | Models baked into the build / fetched at startup, CPU-only inference — no GPU, no heavy backend |
| **Why it matters** | Voice generation without paying per-character API bills |

### 📈 Grid Trading Bot

> Automated grid-trading bot built in Python. Copyright registered (LD-20260186391); co-author/co-owner.

---

## Achievements

- 📚 **LinkToEpub** — live product, 408 websites supported, 56,000+ books in the community library, real daily users
- 🎙️ **Neural TTS on lightweight platforms** — Piper ONNX + emotion detection running CPU-only where TTS normally doesn't fit
- 🎧 **Webtoon Audio** — automated EPUB-to-audiobook pipeline publishing complete series on YouTube
- 📈 **Grid Trading Bot** — copyright registered (LD-20260186391)
- 🎓 **B.Tech CSE-SE, ADYPU Pune 2026** — CGPA 7.56/10, First Class, zero backlogs
- ☁️ **Certifications** — Oracle Cloud Infrastructure and AWS re/Start Graduate

---

## GitHub Analytics

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=rasadonly&theme=tokyonight" height="165" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=rasadonly&theme=tokyonight" height="165" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=rasadonly&theme=tokyonight&hide_border=true&background=0A2540" />

</div>

---

<div align="center">

<img src="https://raw.githubusercontent.com/rasadonly/rasadonly/output/github-contribution-grid-snake-dark.svg" alt="Contribution snake" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:155E8A,50:0E3A5D,100:0A2540&height=110&section=footer" />

**Based in Pune, open to relocating within India. Happy to connect with engineers building products people actually use.**

</div>
