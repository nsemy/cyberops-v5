# 🛡️ Security Testing Guide — CyberOPS v5

> Run all tests against your own instance only. Never test systems you don't own.

**Target:** `http://localhost:8080`

---

## 🛠️ Tool Installation

```bash
# Ubuntu / Linux Mint
sudo snap install zaproxy --classic           # OWASP ZAP
sudo apt install nikto nmap gobuster -y       # Web scanners
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Windows (PowerShell)
# Download OWASP ZAP from zaproxy.org
# Install Nmap from nmap.org
```

---

## Phase 1 — Reconnaissance

```bash
# Port scan
nmap -sV -p 80,8080,443,11434 localhost
# Expected: Only port 8080 open

# Service headers
curl -I http://localhost:8080
# Check: Server header should NOT show nginx version number
```

---

## Phase 2 — Automated Scanning

```bash
# Nikto web server scan
nikto -h http://localhost:8080 -output nikto_report.txt

# OWASP ZAP headless scan
zaproxy -cmd -quickurl http://localhost:8080 -quickout /tmp/zap_report.html

# Directory enumeration
gobuster dir -u http://localhost:8080 -w /usr/share/wordlists/dirb/common.txt

# Docker image CVE scan
trivy image cyberops-v5 --severity HIGH,CRITICAL
```

---

## Phase 3 — Critical Manual Tests

### 🔴 Test 1 — API Key Leakage (Critical)

```bash
# Linux
curl -s http://localhost:8080/index.html | grep -i "sk-ant\|gsk_\|api.key"

# Windows PowerShell
curl -s http://localhost:8080/index.html | Select-String "sk-ant","gsk_","api.key"

# PASS: No output
# FAIL: Any key found → rotate immediately at provider console
```

### 🔴 Test 2 — Sensitive File Exposure

```bash
for path in /.env /.git/config /package.json /docker-compose.yml /Dockerfile; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "http://localhost:8080$path")
  echo "HTTP $code → $path"
done
# All should return: 404
```

### 🟠 Test 3 — Security Headers

```bash
curl -I http://localhost:8080 | grep -i "x-frame\|x-content\|x-xss\|referrer\|content-security"
# Must show all 5 headers
```

### 🟠 Test 4 — Rate Limiting

```bash
for i in $(seq 1 25); do
  code=$(curl -s -o /dev/null -w "%{http_code}" \
    -X POST http://localhost:8080/api/anthropic/v1/messages \
    -H "Content-Type: application/json" \
    -d '{"model":"claude-sonnet-4-20250514","max_tokens":1,"messages":[{"role":"user","content":"x"}]}')
  echo "Request $i: HTTP $code"
done
# PASS: HTTP 429 appears after ~20 requests
# FAIL: All 200 — no rate limiting (credit drain risk)
```

### 🟡 Test 5 — CORS

```bash
curl -X OPTIONS http://localhost:8080/api/anthropic/v1/messages \
  -H "Origin: https://evil.com" \
  -v 2>&1 | grep -i "access-control"
# PASS: No Access-Control-Allow-Origin header
```

### 🟡 Test 6 — XSS in Chat

Send these in the chat input and verify they render as text, NOT execute:
```
<script>alert('XSS')</script>
<img src=x onerror=alert(1)>
javascript:alert(1)
```

---

## Quick All-in-One Script

```bash
#!/bin/bash
TARGET="http://localhost:8080"
PASS=0; FAIL=0

check() {
  if eval "$2"; then echo "✅ $1"; ((PASS++)); else echo "❌ $1"; ((FAIL++)); fi
}

echo "=== CyberOPS v5 Security Check ==="
check "No API keys in HTML"     "! curl -s $TARGET/index.html | grep -qi 'sk-ant\|gsk_'"
check ".env not accessible"     "[ \$(curl -s -o /dev/null -w '%{http_code}' $TARGET/.env) = '404' ]"
check ".git not accessible"     "[ \$(curl -s -o /dev/null -w '%{http_code}' $TARGET/.git/config) = '404' ]"
check "X-Frame-Options set"     "curl -sI $TARGET | grep -qi 'x-frame-options'"
check "X-Content-Type set"      "curl -sI $TARGET | grep -qi 'x-content-type-options'"
check "Server version hidden"   "! curl -sI $TARGET | grep -i 'Server:' | grep -q '/'"
check "Health endpoint works"   "[ \$(curl -s -o /dev/null -w '%{http_code}' $TARGET/health) = '200' ]"
echo ""
echo "Results: $PASS passed, $FAIL failed"
```

---

## Report Template

```markdown
# CyberOPS v5 — Security Assessment
Date: [DATE]
Tester: [NAME]
Target: http://localhost:8080

## Results
| Test | Result | Notes |
|------|--------|-------|
| API Key Leakage | ✅ / ❌ | |
| Sensitive File Exposure | ✅ / ❌ | |
| Security Headers | ✅ / ❌ | |
| Rate Limiting | ✅ / ❌ | |
| CORS | ✅ / ❌ | |
| XSS | ✅ / ❌ | |
| Docker CVE Scan | ✅ / ❌ | |

## Findings
[List any failures with severity and remediation]
```
