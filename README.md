# Nagwa Ali

**Full-stack developer. From the physical hardware a user touches, to the dashboard that runs the business.**

I ship across the whole stack and across multiple industries — healthcare, HR, parcel lockers, e-commerce, accounting/ERP, AI tooling. Comfortable moving between Django, Flutter, FastAPI, Node.js, PHP, and now Go, because the problem rarely cares which language you solve it in. I've been the person who writes the serial-port driver AND the admin UI AND the Celery task that glues them — on the same project.

---

## What I'm working on

- Rebuilding a production parcel-locker backend from **Django → Go** — single static binary deployment, Ed25519-signed licensing, hardware-bound per site.
- A set of [**Claude Code skills**](https://github.com/Nagwa138/claude-skills) that enforce a disciplined `requirements → plan → develop → test → review → verify` dev loop.
- A **Go time-tracker** that auto-detects which project I'm working on across every app (editor, terminal, browser, AI tools) — no manual switching, no config.

---

## Domains I've shipped in

- **IoT / Smart lockers** — parcel-locker platform with RS-485 cell control, on-site Mini-PC agents, offline-tolerant sync
- **Healthcare** — clinic management systems (patients, appointments, billing)
- **HR** — full HR platform with an **embedded AI assistant** built into the dashboard (natural-language queries over HR data), plus a feature-gap analysis against Zoho People
- **E-commerce** — multiple storefronts and backends
- **Accounting / ERP** — contributions to and customizations of Daftra and ERP outsourcing projects
- **AI tooling** — LLM-backed agents (infra agent, code agent), Claude Code skills
- **Dev tooling** — Go time-tracker, project workflow automation

---

## Tech I ship with

**Backend**
Python (Django + DRF + Celery + Channels), FastAPI, Node.js, PHP, Go

**Frontend**
Flutter (web / Android / iOS / desktop), HTML, CSS, server-side templates

**Databases & infra**
PostgreSQL, SQLite, MySQL, Redis, Docker, Docker Compose, WebSockets (Daphne / Channels)

**Hardware / IoT**
RS-485 over FTDI, custom frame protocols with CRC, kiosk deployments on Ubuntu Mini-PCs

**AI tooling**
Claude Code (authored custom skills + workflow agents), LLM agent architecture

**Ops**
Static-binary deployments, offline-first design, cross-compiled builds, structured logging

---

## Featured work

**[claude-skills](https://github.com/Nagwa138/claude-skills)** &nbsp; *public*
Six Claude Code skills that enforce a disciplined dev loop: numbered requirements map to numbered tasks map to tests map to an audit. Nothing drifts.

**tracker** &nbsp; *private*
Go CLI for Windows. Polls the active window every 5 s, auto-learns project names from VS Code titles, attributes time to the right project across every app. Idle-aware, single `.exe`, zero config.

**IMBox Smart Locker** &nbsp; *commercial / closed source*
Multi-tenant smart parcel-locker platform. Two Django backends (central VPC + on-site Mini-PC) driving physical cell boards over RS-485, Flutter dashboard + kiosk frontend, offline-tolerant sync, courier/customer QR flow. I work the whole stack — from the 7-byte RS-485 frame to the admin UI. Being ported to Go.

**HR platform with embedded AI assistant** &nbsp; *client work*
Full HR system with an LLM-powered assistant embedded in the dashboard — users ask questions in natural language and get answers backed by the live HR database (employees, leave balances, payroll, org chart). Includes a Zoho People feature-gap analysis.

**Clinic, ERP, e-commerce platforms** &nbsp; *client work*
Backends and dashboards across multiple industries. Django, PHP, Flutter.

---

## Contact

- Email — [nnnnali123@gmail.com](mailto:nnnnali123@gmail.com)
- LinkedIn — [linkedin.com/in/nagwa-ali-19703619a](https://www.linkedin.com/in/nagwa-ali-19703619a/)

---

## GitHub

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=Nagwa138&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nagwa138&layout=compact&hide_border=true&langs_count=8" alt="Top languages" height="165" />
</p>

<p>
  <img src="https://streak-stats.demolab.com/?user=Nagwa138&hide_border=true" alt="GitHub streak" />
</p>
