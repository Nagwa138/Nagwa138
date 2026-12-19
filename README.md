<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=240&section=header&text=Nagwa%20Ali&fontSize=76&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="banner" />

<a href="mailto:nnnnali123@gmail.com">
  <img src="https://img.shields.io/badge/%F0%9F%9F%A2_Open_to_Work-Senior_Full--stack_%2F_Backend_Engineer_%E2%80%A2_Remote_%2F_EMEA-10B981?style=for-the-badge" alt="open to work" />
</a>

<h2>Full-stack developer &nbsp;·&nbsp; Django, Laravel, Next.js &nbsp;·&nbsp; Go, Python, PHP &nbsp;·&nbsp; IoT &amp; AI-integrated systems</h2>

<a href="https://www.linkedin.com/in/nagwa-ali-19703619a/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=36BCF7&center=true&vCenter=true&width=820&height=50&lines=Shipping+across+the+whole+stack+%E2%80%94+hardware+to+cloud;Django+%2F+Laravel+%2F+Next.js+in+production+for+many+industries;Django+%E2%86%92+Go+migration+for+hardware-backed+systems;AI-integrated+enterprise+apps+%28embedded+LLM+assistants%29" alt="typing" />
</a>

<br />

<img src="https://komarev.com/ghpvc/?username=Nagwa138&style=for-the-badge&color=36BCF7&label=Profile+Views" alt="views" />
<img src="https://img.shields.io/github/followers/Nagwa138?label=Followers&style=for-the-badge&color=36BCF7" alt="followers" />
<img src="https://img.shields.io/github/stars/Nagwa138?label=Stars&style=for-the-badge&color=36BCF7" alt="stars" />

</div>

<img src="https://raw.githubusercontent.com/trinib/trinib/snake/github-snake.svg" alt="divider" width="100%" height="2" />

### Currently Building

<div align="center">

<img src="https://img.shields.io/badge/In_Progress-Django%20%E2%86%92%20Go%20migration%20(hardware--backed%20system)-36BCF7?style=for-the-badge" />
<img src="https://img.shields.io/badge/Shipping-HR%20Platform%20with%20embedded%20AI%20assistant-9C27B0?style=for-the-badge&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/Open%20Source-claude--skills%20%2F%20tracker-181717?style=for-the-badge&logo=github&logoColor=white" />

</div>

---

### About

I ship across the whole stack and across many industries. I'm the person who writes the **serial-port driver**, the **Celery task** that schedules it, AND the **admin UI** — on the same project, in the same week.

---

### Core Expertise

<div align="center">

<img src="https://img.shields.io/badge/Full--stack%20Engineering-36BCF7?style=for-the-badge&logo=stackblitz&logoColor=white" />
<img src="https://img.shields.io/badge/IoT%20%26%20Hardware%20Integration-E74C3C?style=for-the-badge&logo=raspberrypi&logoColor=white" />
<img src="https://img.shields.io/badge/AI%20%2F%20LLM%20Integration-9C27B0?style=for-the-badge&logo=anthropic&logoColor=white" />

<br />

<img src="https://img.shields.io/badge/Backend%20Architecture-2E8B57?style=for-the-badge&logo=serverless&logoColor=white" />
<img src="https://img.shields.io/badge/Modern%20Web%20Frontend-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Cross--platform%20Mobile-02569B?style=for-the-badge&logo=flutter&logoColor=white" />

</div>

---

### Industries Delivered

<div align="center">

<img src="https://img.shields.io/badge/Healthcare-F44336?style=flat-square" />
<img src="https://img.shields.io/badge/Human%20Resources-4CAF50?style=flat-square" />
<img src="https://img.shields.io/badge/Smart%20Lockers%20%2F%20IoT-795548?style=flat-square" />
<img src="https://img.shields.io/badge/E--commerce-FF9800?style=flat-square&logo=shopify&logoColor=white" />
<img src="https://img.shields.io/badge/ERP%20%26%20Accounting-607D8B?style=flat-square" />
<img src="https://img.shields.io/badge/Enterprise%20Dashboards-5C2D91?style=flat-square" />
<img src="https://img.shields.io/badge/AI%20Agents%20%26%20Tooling-9C27B0?style=flat-square&logo=anthropic&logoColor=white" />

</div>

---

### Tech Stack

<div align="center">

**Primary — daily driver**

<img src="https://skillicons.dev/icons?i=python,django,fastapi,php,laravel,nodejs,nextjs,react,flutter,dart,postgres,docker&perline=12" />

**Fluent**

<img src="https://skillicons.dev/icons?i=go,flask,symfony,ts,js,tailwind,mysql,redis,sqlite,linux,git,nginx&perline=12" />

**Also use**

<img src="https://skillicons.dev/icons?i=html,css,bash,anthropic,github,vscode&perline=12" />

</div>

---

### Projects (NDA — architecture included)

#### Smart Parcel Locker Platform &nbsp; <sub>_employer • NDA_</sub>

Multi-tenant smart parcel-locker platform. Two Django backends (central VPC + on-site Mini-PC) driving physical cell boards over RS-485, Flutter dashboard + kiosk, offline-tolerant sync.

```mermaid
flowchart LR
    DASH[Flutter Dashboard] -- HTTPS --> VPC
    KIOS[Flutter Kiosk] -- HTTPS --> MPC
    subgraph VPC["Central VPC (Django)"]
        API1[REST API]
        DB1[(Postgres)]
        CEL[Celery + Redis]
        API1 <--> DB1
        CEL <--> DB1
    end
    subgraph MPC["On-site Mini-PC (Django)"]
        API2[REST API]
        DB2[(SQLite mirror)]
        DRV[Serial driver]
        API2 <--> DB2
        API2 --> DRV
    end
    VPC <-- push/pull sync --> MPC
    DRV -- RS-485 / FTDI --> HW[(Cell Control Board)]
```

My work spans the full stack: 7-byte RS-485 frame + CRC8 · offline-tolerant sync · bcrypt QR codes · multi-org billing. **Being rewritten in Go** with Ed25519-signed license + hardware fingerprint binding.

**Beyond engineering** — co-lead technical product walkthroughs and architecture demos for **international partners and prospective clients** alongside engineering management. Translate the system (Django, Mini-PC, RS-485 board) into end-user outcomes stakeholders can act on.

`Django` `DRF` `Celery` `Flutter` `Postgres` `pyserial` `Go` *(in progress)*

---

#### HR Platform with Embedded AI Assistant &nbsp; <sub>_client • NDA_</sub>

Full HR system with an LLM-powered assistant in the dashboard. Users ask in natural language (*"how much annual leave does finance have left?"*), get grounded, permission-aware answers from live data.

```mermaid
flowchart LR
    U[User question] --> UI[Flutter UI]
    UI --> API[Django API]
    API --> PERM[Permission filter]
    PERM --> LLM[LLM: NL → structured query]
    LLM --> ORM[Django ORM]
    ORM --> DB[(HR Postgres)]
    DB --> ORM
    ORM --> GND[Grounded answer builder]
    GND --> API
    API --> UI
```

`Django` `Flutter` `Postgres` `LLM API` · Includes a full Zoho People feature-gap analysis.

---

#### Public repos

<div align="center">

<a href="https://github.com/Nagwa138/claude-skills">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Nagwa138&repo=claude-skills&theme=react&hide_border=true&bg_color=0D1117" />
</a>
<a href="https://github.com/Nagwa138/tracker">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Nagwa138&repo=tracker&theme=react&hide_border=true&bg_color=0D1117" />
</a>

</div>

**Also shipped** &nbsp;·&nbsp; clinic management · ERP / Daftra customization · multiple e-commerce storefronts (Next.js + Django) · AI agents · enterprise dashboards.

---

### Contribution snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nagwa138/Nagwa138/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Nagwa138/Nagwa138/output/github-snake.svg" />
  <img alt="contribution snake eating my green squares" src="https://raw.githubusercontent.com/Nagwa138/Nagwa138/output/github-snake-dark.svg" />
</picture>

</div>

---

### Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Nagwa138&show_icons=true&hide_border=true&count_private=true&include_all_commits=true&theme=react&bg_color=0D1117&icon_color=36BCF7&title_color=36BCF7" height="180" />
<img src="https://streak-stats.demolab.com/?user=Nagwa138&theme=react&hide_border=true&background=0D1117&stroke=36BCF7&ring=36BCF7&fire=36BCF7&currStreakLabel=36BCF7&date_format=M%20j%5B%2C%20Y%5D" height="180" />

<br />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nagwa138&layout=donut-vertical&hide_border=true&theme=react&bg_color=0D1117&title_color=36BCF7&langs_count=10" height="320" />

</div>

---

### Hire me

<div align="center">

Open to **Senior Full-stack / Backend Engineer** roles.
Remote-first, timezone-friendly for **EMEA & Europe** · Available for full-time and contract.

Strongest fits — teams building on **Python / Django**, **PHP / Laravel**, **Next.js / React**, **Flutter**, or **Go** &nbsp;·&nbsp; bonus if you work with hardware integration or embedded AI.

<a href="mailto:nnnnali123@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="email" />
</a>
<a href="https://www.linkedin.com/in/nagwa-ali-19703619a/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="linkedin" />
</a>
<a href="https://github.com/Nagwa138">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="github" />
</a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" alt="footer" />

</div>
