# 🔐 Security Policy — CyberOPS v5

## Supported Versions

| Version | Supported |
|---------|-----------|
| v5.x | ✅ Active support |
| v4.x | ⚠️ Critical fixes only |
| < v4 | ❌ Not supported |

---

## 🚨 Reporting a Vulnerability

**Do NOT open a public GitHub issue for security vulnerabilities.**

Report privately:
- 📧 Email: `security@YOUR_DOMAIN.com`
- 🔒 GitHub: **Security → Report a Vulnerability** (private disclosure)

**Include in your report:**
1. Description of the vulnerability
2. Steps to reproduce
3. Potential impact
4. Suggested fix (if any)

**Response SLA:**
- Acknowledgement: **24 hours**
- Triage and assessment: **72 hours**
- Critical fix release: **7 days**

---

## 🛡️ Security Architecture

### Secret Flow

```
.env (on your machine)
  │
  ▼
docker-compose.yml  (passes env vars to container)
  │
  ▼
entrypoint.sh  (runs at container startup)
  │  envsubst injects key values into nginx.conf
  ▼
nginx.conf  (running inside container)
  │  proxy_set_header x-api-key "${ANTHROPIC_API_KEY}"
  ▼
api.anthropic.com  (external API)
```

**The browser NEVER receives key values.**
Any user inspecting network traffic or browser developer tools will see:
- Requests going to `/api/anthropic/...` (local proxy)
- No `x-api-key` or `Authorization` headers visible
- No key values anywhere in the JavaScript bundle

---

## 🔒 Implemented Controls

| Control | Implementation | Location |
|---------|---------------|---------|
| API keys server-side only | Nginx proxy injection | `docker/nginx.conf.template` |
| Runtime secret injection | envsubst at startup | `docker/entrypoint.sh` |
| Rate limiting — AI endpoints | 20 req/min per IP | Nginx `limit_req` zone |
| Rate limiting — Intel endpoints | 30 req/min per IP | Nginx `limit_req` zone |
| X-Frame-Options | SAMEORIGIN | Nginx `add_header` |
| X-Content-Type-Options | nosniff | Nginx `add_header` |
| X-XSS-Protection | 1; mode=block | Nginx `add_header` |
| Referrer-Policy | strict-origin-when-cross-origin | Nginx `add_header` |
| Content-Security-Policy | Restrictive CSP | Nginx `add_header` |
| Server version hidden | `server_tokens off` | Nginx |
| `.env` excluded from git | Listed in `.gitignore` | `.gitignore` |

---

## ✅ Secure Deployment Checklist

```
[ ] .env is NOT committed to git
[ ] git show HEAD:.env returns fatal error (not found)
[ ] No API keys appear in src/ files
[ ] main.jsx contains NO window._KEY assignments (Docker mode)
[ ] docker compose logs shows all keys as ✅ Loaded
[ ] curl http://localhost:8080/index.html | grep -i "sk-ant" returns nothing
[ ] curl -o /dev/null -w "%{http_code}" http://localhost:8080/.env returns 404
[ ] Security headers verified with: curl -I http://localhost:8080
[ ] trivy image cyberops-v5 shows no CRITICAL CVEs
```

---

## ⚠️ Known Risk: Previous v1 Deployment

If you followed an earlier version of the deployment guide that included `window._KEY = import.meta.env.VITE_KEY` lines in `main.jsx` — **your keys were exposed to the browser**.

**Immediate actions required:**
1. Rotate all keys at each provider console
2. Remove `window._KEY` lines from `main.jsx`
3. Rebuild: `docker compose up -d --build`
4. Re-run the security verification commands above

