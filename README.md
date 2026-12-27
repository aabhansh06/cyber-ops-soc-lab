# SOC L1 & Blue Team Lab — Cyber Ops Labs

A single-file, browser-based SOC L1 analyst training lab inspired by TryHackMe's SIEM Simulator and LetsDefend's alert triage workflow. Zero dependencies, runs offline, fully stateful.

---

## Live Demo

Open `soc-lab.html` directly in any modern browser (Chrome, Edge, Firefox, Safari). No server, no internet, no setup required.

---

## Features

- **Alert Queue** — 6 realistic security alerts with severity, MITRE ATT&CK IDs, timestamps, and status badges
- **Investigation Workbench** — 4 tabs: Investigation, Log Viewer/SIEM, Terminal, Case Notes & Firewall
- **Triage Playbook** — Step-by-step checklist per alert (ownership, logs, IOC, verdict)
- **Log Viewer / SIEM** — 28 logs across `auth.log`, `firewall.csv`, `dns.log`, `powershell.log` with searchable table and click-to-pivot on IPs
- **Interactive Terminal** — Vanilla JS terminal with 8 commands, command history (↑/↓ arrows), no xterm.js
- **Stateful Everything** — Blocking IPs, triaging alerts, escalating, unblocking all update counters, badges, notes, and firewall rules in real time
- **Dark/Light Theme** — Default dark SOC theme, toggle persisted in localStorage
- **Live IST Clock** — Real-time Asia/Kolkata time in topbar
- **Persistence** — State saved to localStorage, survives page refresh
- **Reset Lab** — One-click restore to default state

---

## Tech Stack

- HTML5
- CSS3 (CSS custom properties for theming)
- Vanilla JavaScript (ES5-compatible, IIFE, no modules)
- localStorage API
- Zero external dependencies

---

## File Structure
