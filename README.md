<!-- Profile README for github.com/zSsky-og -->

<div align="center">

<a href="https://github.com/zSsky-og">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&duration=3000&pause=800&color=7AA2F7&center=true&vCenter=true&width=620&lines=Hey%2C+I'm+Ibad+%F0%9F%91%8B;CRM+builder+%E2%80%A2+Frappe+%E2%80%A2+Self-hosting;I+automate+the+boring+stuff;Islamabad+%F0%9F%87%B5%F0%9F%87%B0+%E2%80%A2+remote+(US%2FUK+hours)" alt="Typing intro" />
</a>

<p>
  <img src="https://komarev.com/ghpvc/?username=zSsky-og&style=flat-square&color=7aa2f7&label=profile+views" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/zSsky-og?style=flat-square&color=bb9af7&label=followers" alt="Followers" />
  <img src="https://img.shields.io/badge/status-building-9ece6a?style=flat-square" alt="Status" />
</p>

</div>

---

### 🧭 About me

I set up CRMs, wire up integrations, and write small tools that save hours. My background is customer support and sales, so I build things people actually use.

- 🔧 Built a **Frappe-based CRM + HR system** for **Elite Cars**, **Platinum Cars** and **Abbey Cars** (UK), self-hosted on Ubuntu
- 🖐️ Connected a **biometric attendance device** to the HR module (live in production)
- 📈 Set up **18 client CRM accounts** end to end: pipelines, workflows, email automation
- 🎮 Building a local tool that turns gameplay recordings into captioned Shorts

---

### 🛠️ Toolbox

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,bash,linux,ubuntu,git,github,vscode,html,css&theme=dark" alt="Skills" />
</p>

<img src="https://img.shields.io/badge/Frappe-0089FF?style=for-the-badge&logo=frappe&logoColor=white" /> <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" /> <img src="https://img.shields.io/badge/Whisper-412991?style=for-the-badge&logo=openai&logoColor=white" /> <img src="https://img.shields.io/badge/systemd-30D475?style=for-the-badge&logo=linux&logoColor=black" /> <img src="https://img.shields.io/badge/NinjaOne_Certified-1E1E1E?style=for-the-badge" />

---

### 🚀 Things I've built

> Click a project to expand it.

<details>
<summary><b>🏢 Frappe CRM + HR system</b> &nbsp;·&nbsp; <code>Frappe</code> <code>Python</code> <code>Ubuntu</code></summary>
<br>

A custom CRM and HR platform I built for three UK companies, self-hosted on their own server:

| 🚗 Company | 📍 Country |
|---|---|
| **Elite Cars** | 🇬🇧 UK |
| **Platinum Cars** | 🇬🇧 UK |
| **Abbey Cars** | 🇬🇧 UK |

- Sales pipelines, workflow automation and email sequences
- 2,000+ leads routed through it
- HR module with a live biometric attendance integration
- A custom portal for managing social media

```mermaid
flowchart LR
  A[🖐️ Biometric device] -->|ADMS push| B[Receiver]
  B --> C[(Frappe HR)]
  D[📥 Leads] --> E[(Frappe CRM)]
  E --> F[📧 Email automation]
  E --> G[📊 Pipelines]
```
</details>

<details>
<summary><b>🎬 clip</b> &nbsp;·&nbsp; long gameplay → vertical captioned shorts &nbsp;·&nbsp; <code>Python</code> <code>FFmpeg</code> <code>Whisper</code></summary>
<br>

Drop a video in, run one command, get 1080×1920 clips with word-by-word captions. Runs fully local on a CPU. Nothing is uploaded.

```mermaid
flowchart LR
  V[🎮 Gameplay .mp4] --> T[faster-whisper<br/>transcript]
  T --> P[Pick best moments]
  P --> C[FFmpeg crop 9:16<br/>+ libass captions]
  C --> O[📱 Shorts / Reels / TikTok]
```
</details>

<details>
<summary><b>📦 keepa-screener</b> &nbsp;·&nbsp; <code>Python</code></summary>
<br>

A Python product screener built on Keepa data.

👉 [View the repo](https://github.com/zSsky-og/keepa-screener)
</details>

<details>
<summary><b>⏱️ uptime logger</b> &nbsp;·&nbsp; <code>Bash</code> <code>systemd</code></summary>
<br>

A bash script on a systemd timer that logs my laptop's uptime and commits it a few times a day.
</details>

---

### 📊 GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=zSsky-og&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=zSsky-og&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=zSsky-og&theme=tokyonight&hide_border=true" alt="Streak" />

<details>
<summary>📈 <b>Show contribution graph</b></summary>
<br>
<img src="https://github-readme-activity-graph.vercel.app/graph?username=zSsky-og&theme=tokyo-night&hide_border=true" alt="Activity graph" />
</details>

</div>

---

### 💬 Quick facts

<details>
<summary>🌍 Where am I?</summary>
Islamabad, Pakistan. I work remote on US (Central) or UK hours.
</details>

<details>
<summary>🗣️ Languages I speak</summary>
English (C2) and Urdu (native).
</details>

<details>
<summary>🎓 Certifications</summary>

- NinjaOne Technician
- NinjaOne Channel Partner Sales Associate
</details>

<details>
<summary>🤝 Open to</summary>
CRM implementation, integration and automation work, and remote support roles.
</details>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,100:bb9af7&height=100&section=footer" width="100%" alt="footer" />

</div>
