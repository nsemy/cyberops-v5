# 📋 Changelog

All notable changes to CyberOPS are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [5.0.0] — 2025

### ✨ Added — v5 New Features
- **🧬 IOC Auto-Extractor** — extracts IPv4, IPv6, domains, SHA256, MD5, SHA1, URLs, emails, CVEs, registry keys, file paths from every AI response
- **🔍 Threat Intel APIs** — real structured lookups: VirusTotal, AbuseIPDB, Shodan
- **📡 CVE Live Feed** — CISA KEV catalog + NVD live search with CVSS/EPSS scores
- **🪟 EVTX Parser** — Windows Event Log analysis with MITRE ATT&CK mapping for 20+ Event IDs
- **🌐 PCAP / Network Analyzer** — Zeek, Suricata, tcpdump, NetFlow, firewall, DNS, proxy log analysis
- **🔄 MISP Integration** — push extracted IOCs directly to MISP instance (optional)
- **📋 Case Management** — per-session cases with severity, status, analyst name, summary, notes
- **📄 Report Generator** — one-click incident report (.md) with full IOC inventory and conversation log
- **💰 Live Cost Tracker** — session spend + free vs paid ratio in sidebar

### 🔐 Security Improvements
- **Removed** `window._KEY` browser exposure pattern — Docker deployment uses Nginx-only key injection
- **Added** rate limiting on all API proxy endpoints (20/min AI, 30/min intel)
- **Added** full security headers: X-Frame-Options, X-Content-Type, X-XSS, Referrer-Policy, CSP
- **Added** `server_tokens off` to hide Nginx version
- **Added** security verification commands to deployment guide

### 🐛 Fixed
- Syntax error in App.jsx quick prompts array (Expected `,` or `]` but found `}`)
- `docker-compose.yml` version attribute deprecation warning

---

## [4.0.0] — 2025

### ✨ Added
- Hybrid AI engine with AUTO mode routing
- Model selector in sidebar (Claude / Groq / Ollama)
- Live cost tracker
- Template prompts per module
- Session persistence per module tab
- Model badge on every message
- Docker deployment with Nginx proxy

### 🧩 Modules Added
- SOC Analyst (Unified L1+L2+L3)
- File Intel with in-browser binary analysis
- Cloud IR (AWS / Azure / GCP)
- Detection Engineering
- Governance (GRC)
- Vuln Management
- IR Planning
- Security Awareness

---

## [3.0.0] — 2025

### ✨ Added
- Separated L1, L2, L3 analyst tiers
- File upload and hash extraction
- Cloud IR panel (AWS/Azure/GCP)
- Detection rules panel
- Sidebar navigation

---

## [2.0.0] — 2025

### ✨ Added
- 8-module platform (SOC Ops + Strategy)
- Collapsible sidebar
- Per-module query counters
- Markdown rendering in responses

---

## [1.0.0] — 2025

### ✨ Added
- Initial release — L1, L2, L3 separate analyst modules
- Claude API integration
- Basic chat interface
