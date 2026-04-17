<div align="center">

# 🛡️ CyberOPS v5
### Hybrid AI Security Platform for SOC Analysts

[![Version](https://img.shields.io/badge/version-5.0-00ff9d?style=flat-square)](https://github.com/lorot/cyberops-v5/releases)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://hub.docker.com)
[![React](https://img.shields.io/badge/react-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Claude](https://img.shields.io/badge/claude-sonnet--4-ff6b35?style=flat-square)](https://anthropic.com)
[![Groq](https://img.shields.io/badge/groq-free-a78bfa?style=flat-square)](https://groq.com)
[![Ollama](https://img.shields.io/badge/ollama-local-ffd700?style=flat-square)](https://ollama.com)

<br/>

> **A portable, self-hosted AI cybersecurity platform combining Claude, Groq, and Ollama for full-spectrum SOC operations — alert triage, APT investigation, file analysis, cloud IR, detection engineering, and real-time threat intelligence.**

<br/>

[📖 Docs](#-table-of-contents) · [🚀 Quick Start](#-quick-start) · [🐳 Docker](#-docker-deployment) · [🔑 API Keys](#-api-key-setup) · [🧩 Modules](#-modules) · [🛡️ Security](#-security)

</div>

---

## 📋 Table of Contents

- [🌟 Overview](#-overview)
- [✨ Features](#-features)
- [🏗️ Architecture](#-architecture)
- [🚀 Quick Start](#-quick-start)
- [🔑 API Key Setup](#-api-key-setup)
- [💻 Local Installation](#-local-installation)
- [🐳 Docker Deployment](#-docker-deployment)
- [⚙️ Configuration](#-configuration)
- [🧩 Modules](#-modules)
- [🤖 Hybrid AI Engine](#-hybrid-ai-engine)
- [💰 Cost Optimization](#-cost-optimization)
- [🛡️ Security](#-security)
- [🐛 Troubleshooting](#-troubleshooting)
- [🗺️ Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🌟 Overview

CyberOPS v5 is a **portable, Docker-ready AI security platform** built for SOC analysts who need deep investigative capability without enterprise-level cost.

### 🎯 Problem → Solution

| ❌ Before CyberOPS | ✅ With CyberOPS v5 |
|---|---|
| Switching between 6+ tools per incident | One unified platform |
| Manual IOC copy-paste across platforms | Auto-extraction from every AI response |
| Enterprise SOC tools at $10k+/year | ~$5–10/month with hybrid AI routing |
| Generic AI with no security context | Specialized analyst prompts per module |
| No cloud IR knowledge base | Native AWS / Azure / GCP analysis |
| Rebuilding detection rules from scratch | YARA, Sigma, KQL, SPL in seconds |
| No threat intel integration | VirusTotal · AbuseIPDB · Shodan live lookups |

---

## ✨ Features

### 🔍 SOC Operations

| Module | Icon | Capabilities |
|--------|------|-------------|
| **SOC Analyst** | `◈` | Unified L1+L2+L3 — triage, investigation, threat hunting, APT analysis |
| **File Intel** | `◆` | In-browser hash extraction, string analysis, PE/ELF parsing, YARA generation |
| **Cloud IR** | `◑` | AWS CloudTrail, Azure Entra ID, GCP Audit Logs — full incident response |
| **Detection Eng** | `◎` | YARA, Sigma, KQL, SPL, EQL, Suricata, Chronicle rules |

### 📋 Security Strategy

| Module | Icon | Capabilities |
|--------|------|-------------|
| **Governance** | `⬡` | ISO 27001, NIST CSF 2.0, NIS2, DORA, GDPR compliance and policy drafting |
| **Vuln Mgmt** | `◇` | CVE/CVSS/EPSS analysis, CISA KEV tracking, patch prioritization |
| **IR Planning** | `◐` | Playbooks, tabletop exercises, crisis communication, BCP/DR |
| **Awareness** | `◯` | Phishing simulations, training programs, KPI frameworks |

### 🆕 v5 Exclusive Capabilities

```
🧬  IOC Auto-Extractor     Extracts IPs, domains, hashes, URLs, CVEs from every AI response
🔍  Threat Intel APIs      VirusTotal · AbuseIPDB · Shodan — real structured API lookups
📡  CVE Live Feed          CISA KEV catalog + NVD live search
🪟  EVTX Parser            Windows Event Log analysis with MITRE ATT&CK mapping (20+ Event IDs)
🌐  PCAP / Network         Zeek, Suricata, tcpdump, NetFlow, firewall log analysis
🔄  MISP Integration       Push extracted IOCs to your MISP instance (optional)
📋  Case Management        Per-session cases with severity, status, analyst, notes
📄  Report Generator       One-click incident report (.md format) with full IOC inventory
💰  Cost Tracker           Live session spend + free vs paid call ratio in sidebar
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    CYBEROPS v5 — Browser                         │
│                                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │  SOC     │ │  File    │ │ Cloud    │ │Detection │  + More    │
│  │ Analyst  │ │  Intel   │ │   IR     │ │   Eng    │            │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘           │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │           HYBRID AI ENGINE (AUTO-ROUTING)                │    │
│  │  ◈ Claude Sonnet  │  ◆ Groq FREE  │  ◉ Ollama LOCAL    │    │
│  └─────────────────────────────────────────────────────────┘    │
└────────────────────────────┬────────────────────────────────────┘
                             │  All API calls proxied via Nginx
                             │  🔐 Keys NEVER reach the browser
┌────────────────────────────▼────────────────────────────────────┐
│                  NGINX PROXY (Docker container)                   │
│                                                                   │
│  /api/anthropic  ──► api.anthropic.com     (Claude AI)          │
│  /api/groq       ──► api.groq.com          (Free Llama 3.3)     │
│  /api/virustotal ──► virustotal.com        (Hash/IP/Domain)      │
│  /api/abuseipdb  ──► abuseipdb.com         (IP Reputation)      │
│  /api/shodan     ──► shodan.io             (Host Recon)          │
│  /api/nvd        ──► nvd.nist.gov          (CVE Database)        │
│  /api/cisa       ──► cisa.gov              (KEV Catalog)         │
│  /api/misp       ──► your-misp.internal    (Threat Sharing)      │
│  /api/ollama     ──► localhost:11434       (Local AI)            │
└─────────────────────────────────────────────────────────────────┘
```

> **Security note:** API keys are injected by Nginx at the server level. The browser only calls `/api/*` proxy routes — keys are never visible in browser developer tools, network traffic, or source code.

---

## 🚀 Quick Start

### 🐳 Docker (Recommended — 4 commands)

```bash
# 1. Clone
git clone https://github.com/lorot/cyberops-v5.git
cd cyberops-v5

# 2. Configure
cp .env.example .env
nano .env        # add your API keys

# 3. Deploy
docker compose up -d --build

# 4. Open
# → http://localhost:8080
```

### 💻 Local Development

```bash
git clone https://github.com/lorot/cyberops-v5.git
cd cyberops-v5
npm install
cp .env.example .env && nano .env
npm run dev
# → http://localhost:5173
```

---

## 🔑 API Key Setup

### 🔶 Anthropic Claude — `ANTHROPIC_API_KEY`

> 💳 ~$0.003/query · Minimum $5 credit · Credits never expire

| Step | Action |
|------|--------|
| 1️⃣ | Go to **[console.anthropic.com](https://console.anthropic.com)** |
| 2️⃣ | **API Keys → Create Key** — name it `cyberops-v5` |
| 3️⃣ | Copy the key — starts with `sk-ant-api03-...` |
| 4️⃣ | Add credits: **Billing → Add Credit → $5 minimum** |
| 5️⃣ | Set limit: **Billing → Usage Limits → $10–20/month** |

---

### 🟣 Groq — `GROQ_API_KEY` — 🆓 FREE

> 🆓 Completely free · No credit card · Fast Llama 3.3 70B · 30 req/min

| Step | Action |
|------|--------|
| 1️⃣ | Go to **[console.groq.com](https://console.groq.com)** |
| 2️⃣ | Sign up — Google / GitHub / email (no card needed) |
| 3️⃣ | **API Keys → Create API Key** — name it `cyberops-v5` |
| 4️⃣ | Copy the key — starts with `gsk_...` |

---

### 🔴 VirusTotal — `VT_API_KEY` — 🆓 Free Tier

> 🆓 Free: 4 lookups/min · 500/day

| Step | Action |
|------|--------|
| 1️⃣ | Go to **[virustotal.com](https://virustotal.com)** |
| 2️⃣ | Sign up → verify email |
| 3️⃣ | Click your avatar → **API Key** |

---

### 🟠 AbuseIPDB — `ABUSEIPDB_KEY` — 🆓 Free Tier

> 🆓 Free: 1,000 checks/day

| Step | Action |
|------|--------|
| 1️⃣ | Go to **[abuseipdb.com](https://abuseipdb.com)** |
| 2️⃣ | Sign up → **Account → API → Create Key** |

---

### 🔵 Shodan — `SHODAN_KEY` — 🆓 Free Tier

> 🆓 Free account available

| Step | Action |
|------|--------|
| 1️⃣ | Go to **[shodan.io](https://shodan.io)** |
| 2️⃣ | Sign up → **[account.shodan.io](https://account.shodan.io)** → copy API Key |

---

### 🟡 Ollama — No Key — 🆓 100% Free Local

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh   # Linux/macOS

# Pull a model (choose based on RAM)
ollama pull llama3.1:8b     # 4.7GB — recommended
ollama pull llama3.2:3b     # 2.0GB — lightweight
ollama pull deepseek-r1:8b  # 4.9GB — best for reasoning

# Verify
ollama list
```

---

## 💻 Local Installation

### Install Node.js v20

```bash
# Ubuntu / Debian / Linux Mint
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# macOS
brew install node@20

# Windows — download from nodejs.org (LTS v20.x.x)

# Verify
node -v    # → v20.x.x
npm -v     # → v9.x.x+
```

### Project Setup

```bash
# Clone and install
git clone https://github.com/lorot/cyberops-v5.git
cd cyberops-v5
npm install

# Environment
cp .env.example .env
nano .env   # add your keys

# Start
npm run dev
# → http://localhost:5173
```

### `src/main.jsx` for Local Dev

> ⚠️ For **local development only** — Docker does NOT need this

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'

// Local dev only — Docker/Nginx handles keys server-side
window._VT_KEY        = import.meta.env.VITE_VT_API_KEY
window._ABUSEIPDB_KEY = import.meta.env.VITE_ABUSEIPDB_KEY
window._SHODAN_KEY    = import.meta.env.VITE_SHODAN_KEY

createRoot(document.getElementById('root')).render(
  <StrictMode><App /></StrictMode>
)
```

---

## 🐳 Docker Deployment

### Install Docker

```bash
# Linux (one-line)
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER   # no sudo after re-login

# Windows / macOS — Docker Desktop from docker.com

# Verify
docker --version
docker compose version
```

### File Structure

```
cyberops-v5/
├── 📄 src/
│   ├── App.jsx              ← Main CyberOPS component
│   └── main.jsx             ← Entry point (no keys for Docker)
├── 🐳 docker/
│   ├── nginx.conf.template  ← Nginx with all 9 API proxies
│   └── entrypoint.sh        ← Runtime key injection at startup
├── 🐳 Dockerfile            ← Multi-stage: Node build → Nginx serve
├── 🐳 docker-compose.yml    ← Container definition
├── ⚙️  vite.config.js       ← Dev proxy config
├── 🔒 .env                  ← Your keys (NEVER commit this)
├── 📋 .env.example          ← Template (safe to commit)
└── 🚫 .gitignore
```

### Deploy

```bash
# Build and start (first time ~3 min)
docker compose up -d --build

# Verify startup
docker compose logs
# ✅ Anthropic Claude
# ✅ Groq (FREE — Llama 3.3 70B)
# ✅ VirusTotal
# ✅ AbuseIPDB
# ✅ Shodan
# 🚀 CyberOPS v5 is running!

# Open browser
# → http://localhost:8080
```

### Docker Commands

| Command | Purpose |
|---------|---------|
| `docker compose up -d` | Start in background |
| `docker compose down` | Stop |
| `docker compose up -d --build` | Rebuild after changes |
| `docker compose logs -f` | Live log stream |
| `docker compose ps` | Container status |
| `docker stats cyberops-v5` | CPU / RAM usage |

---

## ⚙️ Configuration

### `.env` Reference

```env
# ── AI MODELS ──────────────────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-api03-...    # Claude (~$0.003/query)
GROQ_API_KEY=gsk_...                  # Groq Llama 3.3 (FREE)
OLLAMA_HOST=localhost                  # Ollama host
OLLAMA_PORT=11434                     # Ollama port

# ── THREAT INTEL (all free tier available) ──────────────────────
VT_API_KEY=...          # VirusTotal — 4 lookups/min, 500/day
ABUSEIPDB_KEY=...       # AbuseIPDB — 1,000 checks/day
SHODAN_KEY=...          # Shodan — free tier

# ── DISABLED — enable later ─────────────────────────────────────
# NVD_API_KEY=...       # NVD — uncomment in nginx.conf too
# MISP_URL=...          # MISP — uncomment in nginx.conf too
# MISP_API_KEY=...

# ── DOCKER ─────────────────────────────────────────────────────
PORT=8080
```

### Auto-Routing Logic

In **AUTO mode**, CyberOPS selects the best model per task:

| Module | Routes To | Reason |
|--------|-----------|--------|
| 🟢 SOC Analyst | **Groq (FREE)** | Routine triage — fast, free |
| 🔶 File Intel | **Claude** | Hash analysis + YARA need quality |
| 🔶 Cloud IR | **Claude** | AWS/Azure/GCP accuracy critical |
| 🔶 Detection Eng | **Claude** | Production rules need precision |
| 🟢 Governance | **Groq (FREE)** | Structured compliance queries |
| 🟢 Vuln Mgmt | **Groq (FREE)** | CVE lookups and prioritization |
| 🟢 IR Planning | **Groq (FREE)** | Playbook generation |
| 🟢 Awareness | **Groq (FREE)** | Content and phishing templates |

> Override anytime with the **Model Selector** in the sidebar.

---

## 🧩 Modules

### ◈ SOC Analyst — Unified L1 · L2 · L3

Scales depth automatically:

```
Simple alert  →  L1: Concise triage + severity + escalation
Suspicious    →  L2: MITRE ATT&CK mapping + kill chain + steps
Complex/APT   →  L3: Full hunt + attribution + detection rules
```

**Example queries:**
```
Triage: suspicious PowerShell spawned by Word.exe on DESKTOP-4F2
Lookup IOC: 185.220.101.42 — threat intel and reputation
Map this attack to MITRE ATT&CK: [paste commands]
Hunt for LOLBins persistence in EDR telemetry
```

---

### ◆ File Intel — Real Binary Analysis

Everything runs **in-browser** — no file leaves your machine:

| Analysis | Method | Output |
|----------|--------|--------|
| Hash computation | Web Crypto API | SHA256 + SHA1 |
| File type | Magic byte analysis | PE/ELF/PDF/ZIP/Script |
| String extraction | Binary parsing | Up to 300 strings |
| Suspicious strings | 15+ IOC pattern categories | C2, LOLBins, injection APIs |
| PE header parsing | DataView binary | Arch, sections, timestamp |
| YARA rule | AI generation | Production-ready rule |

---

### ◑ Cloud IR — AWS · Azure · GCP

| Platform | Log Sources |
|----------|------------|
| ☁️ **AWS** | CloudTrail · GuardDuty · VPC Flow · S3 Access · Security Hub |
| ⬡ **Azure** | Entra ID Sign-in · Activity Log · Defender Alerts · NSG Flow · Sentinel |
| ◉ **GCP** | Cloud Audit · SCC · VPC Flow · IAM Audit · Chronicle |

Output: Timeline · Actor profiling · Blast radius · MITRE ATT&CK Cloud · Containment CLI commands · Detection queries

---

### ◎ Detection Engineering

| Rule Format | Target Platforms |
|-------------|-----------------|
| **YARA** | File/malware — any AV/EDR |
| **Sigma** | Platform-agnostic SIEM |
| **KQL** | Microsoft Sentinel / Defender for Endpoint |
| **SPL** | Splunk Enterprise Security |
| **EQL** | Elastic SIEM |
| **Suricata/Snort** | Network IDS/IPS |
| **Chronicle/YARA-L** | Google SecOps |

Every rule includes: MITRE ATT&CK tags · False positive analysis · Tuning guide · Test cases

---

### 🧬 IOC Extractor

Auto-extracted from **every AI response**:

| Type | Example | Color |
|------|---------|-------|
| IPv4 | `185.220.101.42` | 🟠 |
| Domain | `evil.example.com` | 🔵 |
| SHA256 | `4a8b2c9f...` | 🟣 |
| URL | `https://c2.evil.io/p` | 🟢 |
| CVE | `CVE-2024-3400` | 🔴 |
| Registry Key | `HKLM\...\Run\backdoor` | 🟡 |
| File Path | `C:\Windows\Temp\evil.exe` | 🟢 |

Features: Auto-dedup · Copy all per type · MISP push · Regex paste zone

---

### 🪟 EVTX Parser — Key Windows Event IDs

| Event ID | Description | Severity | MITRE |
|----------|------------|----------|-------|
| `1102` | Audit Log Cleared | 🔴 Critical | T1070.001 |
| `4104` | PowerShell ScriptBlock | 🟠 High | T1059.001 |
| `4698` | Scheduled Task Created | 🟠 High | T1053.005 |
| `4732` | Added to Local Group | 🟠 High | T1069.001 |
| `7045` | New Service Installed | 🟠 High | T1543.003 |
| `4625` | Failed Logon | ⚠️ Warn | T1110 |
| `4624` | Successful Logon | ℹ️ Info | T1078 |
| `4688` | Process Creation | ℹ️ Info | T1059 |

---

### 📡 CVE Live Feed

| Source | Provides |
|--------|----------|
| **⚡ CISA KEV** | Actively exploited CVEs with patch due dates |
| **🔍 NVD Search** | CVE ID or keyword search — CVSS + EPSS scores |

---

### 📋 Case Management

Each module session maintains a case:

| Field | Options |
|-------|---------|
| Case Name | Free text / ticket ID |
| Analyst | Analyst name |
| Severity | Critical · High · Medium · Low · Info |
| Status | Open · In Progress · Escalated · Closed |
| Summary | Executive summary |
| Notes | Investigation notes / timeline / evidence |

---

### 📄 Report Generator

Click **📄 REPORT** at any time. Report includes:
- Case metadata (name, analyst, severity, status)
- Executive summary + investigation notes
- All extracted IOCs organized by type
- Full conversation transcript with model per message
- Session cost and query count
- Download as `.md` file

---

## 🤖 Hybrid AI Engine

| Model | Cost | Speed | Quality | Web Search |
|-------|------|-------|---------|------------|
| ◈ **Claude Sonnet** | ~$0.003/q | Fast | ⭐⭐⭐⭐⭐ | ✅ Real-time |
| ◆ **Groq Llama 3.3** | **FREE** | Very fast | ⭐⭐⭐⭐ | ❌ |
| ◉ **Ollama** | **FREE** | Varies | ⭐⭐⭐ | ❌ |

---

## 💰 Cost Optimization

| Usage Pattern | AUTO Routing | Claude Only |
|--------------|--------------|-------------|
| 10 tickets/day | **~$3–8/month** | ~$15–25/month |
| 30 tickets/day | **~$8–15/month** | ~$40–60/month |
| 50+ tickets/day | **~$15–25/month** | ~$90–150/month |

**Top tips:**
1. ✅ Use **AUTO mode** — routes ~80% to Groq for free
2. 📋 Use **Templates** button — pre-optimized prompts = fewer tokens
3. 🗑️ **Clear sessions** between unrelated incidents
4. ⚠️ Set **billing alerts** at `console.anthropic.com → Billing → Usage Limits`

---

## 🛡️ Security

### Architecture

```
.env  ──►  Docker  ──►  entrypoint.sh  ──►  Nginx
                                             │
                                             ├─ injects x-api-key for Anthropic
                                             ├─ injects Authorization for Groq
                                             ├─ injects x-apikey for VirusTotal
                                             └─ injects Key for AbuseIPDB

Browser sees: /api/* routes only
Browser never sees: any key value
```

### Default Security Controls

| Control | Status |
|---------|--------|
| API keys server-side only | ✅ Nginx proxy injection |
| Runtime key injection | ✅ `entrypoint.sh` envsubst |
| Rate limiting on AI endpoints | ✅ 20 req/min |
| Rate limiting on intel endpoints | ✅ 30 req/min |
| Security headers (X-Frame, X-Content, CSP) | ✅ Nginx |
| Server version hidden | ✅ `server_tokens off` |
| `.env` excluded from git | ✅ `.gitignore` |

### Security Verification

```bash
# Run after every deployment

# 1. No API keys in browser HTML
curl -s http://localhost:8080/index.html | grep -i "sk-ant\|gsk_"
# Expected: no output

# 2. .env not accessible
curl -o /dev/null -w "%{http_code}" http://localhost:8080/.env
# Expected: 404

# 3. Security headers present
curl -I http://localhost:8080 | grep -i "x-frame\|x-content\|x-xss"

# 4. Health check
curl http://localhost:8080/health
# Expected: ok
```

> ⚠️ If you previously used a version that had `window._KEY` in `main.jsx` — rotate all exposed keys at each provider console immediately.

---

## 🐛 Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `NetworkError fetching resource` | Proxy not configured | Check `vite.config.js` or rebuild Docker |
| `CORS: set anthropic-dangerous-direct-browser-access` | Missing Nginx header | `docker compose up -d --build` |
| `Credit balance too low` | No Anthropic credits | Add $5 at `console.anthropic.com` |
| `401 Unauthorized` | Wrong API key | Fix key in `.env`, rebuild |
| `429 Too Many Requests` | Rate limit | Switch model or wait 1 min |
| Build fails: `Expected , or ]` | Syntax error in App.jsx | Download latest App.jsx from releases |
| App shows Vite default page | App.jsx not replaced | `copy CyberSOC_v5.jsx src/App.jsx` and rebuild |
| Container exits immediately | Bad Nginx config or missing env var | `docker compose logs --tail=50` |

### Full Reset

```bash
docker compose down
docker rmi cyberops-v5-cyberops
docker compose up -d --build
```

---

## 🗺️ Roadmap

### ✅ v5.0 — Current
- [x] Hybrid AI engine (Claude + Groq + Ollama)
- [x] IOC auto-extractor with MISP push
- [x] VirusTotal / AbuseIPDB / Shodan integration
- [x] CVE live feed (CISA KEV + NVD)
- [x] EVTX Windows Event Log parser
- [x] PCAP / Network log analysis
- [x] Per-session case management
- [x] Incident report generator
- [x] Docker with full Nginx proxy + security headers
- [x] Rate limiting on all API endpoints

### 🔄 v6.0 — Planned
- [ ] Session persistence (IndexedDB — survive page refresh)
- [ ] Multi-incident tabs per module
- [ ] MITRE ATT&CK Navigator visualization
- [ ] PDF / DOCX report export
- [ ] Webhook receiver for SIEM alert ingestion
- [ ] Sigma rule validator

### 🔮 v7.0 — Future
- [ ] Backend (Node.js) for full persistence and multi-user support
- [ ] Authentication and team access control
- [ ] Bidirectional MISP sync
- [ ] Scheduled threat hunting queries

---

## 📊 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 · Vite · Share Tech Mono / Rajdhani |
| AI — Premium | Anthropic Claude Sonnet 4 |
| AI — Free | Groq Llama 3.3 70B |
| AI — Local | Ollama (any compatible model) |
| Proxy / Server | Nginx Alpine |
| Containers | Docker · Docker Compose |
| Threat Intel | VirusTotal · AbuseIPDB · Shodan · NVD · CISA |
| IOC Sharing | MISP (optional) |
| Frameworks Referenced | MITRE ATT&CK · NIST SP 800-61 · ISO 27001 |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m '✨ feat: add your feature'`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request

**Commit conventions:**
```
✨ feat:      New feature or module
🐛 fix:       Bug fix
📖 docs:      Documentation update
🔐 security:  Security improvement
🐳 docker:    Docker/Nginx/deployment change
⚡ perf:      Performance improvement
🧬 intel:     Threat intelligence integration
```

---

## ⚠️ Disclaimer

CyberOPS v5 is an independent open-source project, not affiliated with Anthropic, Groq, Ollama, VirusTotal, AbuseIPDB, Shodan, CISA, or MISP. All trademarks belong to their respective owners.

This tool is intended for **legitimate security operations use only**.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built by a SOC analyst · For SOC analysts**

`◈ Claude` · `◆ Groq FREE` · `◉ Ollama` · `🐳 Docker` · `🛡️ MITRE ATT&CK`

<br/>

⭐ **Star this repo if CyberOPS helped your SOC workflow!**

</div>
