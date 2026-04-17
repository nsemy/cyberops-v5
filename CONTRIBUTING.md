# 🤝 Contributing to CyberOPS v5

Thank you for your interest in contributing! CyberOPS is built by SOC analysts for SOC analysts.

---

## 🚀 Getting Started

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/cyberops-v5.git
cd cyberops-v5
npm install
```

### 2. Create a Branch

```bash
# Feature
git checkout -b feature/your-feature-name

# Bug fix
git checkout -b fix/bug-description

# Security improvement
git checkout -b security/improvement-name
```

### 3. Set Up Environment

```bash
cp .env.example .env
# Add at minimum ANTHROPIC_API_KEY and GROQ_API_KEY for testing
```

### 4. Start Dev Server

```bash
npm run dev
# → http://localhost:5173
```

---

## 📝 Commit Convention

Use conventional commits with emojis:

| Prefix | When to Use |
|--------|-------------|
| `✨ feat:` | New feature or module |
| `🐛 fix:` | Bug fix |
| `📖 docs:` | Documentation changes |
| `🔐 security:` | Security improvement |
| `🐳 docker:` | Docker/Nginx/deployment change |
| `⚡ perf:` | Performance improvement |
| `🧬 intel:` | Threat intel integration |
| `🎨 style:` | UI/UX improvements |
| `♻️ refactor:` | Refactoring without feature change |

**Examples:**
```
✨ feat: add MalwareBazaar hash lookup to File Intel panel
🐛 fix: resolve IOC dedup issue for IPv6 addresses
🔐 security: add HSTS header to Nginx config
🧬 intel: integrate Shodan banner data display
```

---

## 🧩 Adding a New Module

1. Add to `MODULES` object in `App.jsx`:

```js
NEW_MODULE: {
  id: "NEW_MODULE",
  label: "Module Name",
  icon: "◈",
  cat: "OPERATIONS",     // or "STRATEGY"
  color: "#hexcolor",
  subtitle: "Short description",
  desc: "Longer description shown on empty state",
  system: `Your specialized system prompt here...`,
}
```

2. Add to `CATS` routing array
3. Add to `AUTO_ROUTE` (assign `"GROQ"` or `"CLAUDE"`)
4. Update README module table
5. Add to `.env.example` if new keys are required

---

## 🔍 Adding a Threat Intel Integration

1. Add proxy route to `vite.config.js` (dev mode)
2. Add `location /api/newservice/` block to `docker/nginx.conf.template`
3. Add env var to `.env.example` and `docker-compose.yml`
4. Add startup check to `docker/entrypoint.sh`
5. Build the UI panel component in `App.jsx`
6. Document in README API Key Setup section
7. Update SECURITY.md if the integration has security implications

---

## 📋 Pull Request Checklist

```
[ ] Code follows existing style and patterns
[ ] No API keys or secrets in any src/ file
[ ] .env.example updated if new env vars added
[ ] vite.config.js AND nginx.conf.template both updated for new proxies
[ ] docker-compose.yml updated if new environment variables
[ ] entrypoint.sh updated for new API key startup checks
[ ] README.md updated for new features
[ ] SECURITY.md updated if security-relevant change
[ ] Tested locally with npm run dev
[ ] Tested with docker compose up -d --build
[ ] Security verification checks pass (see SECURITY.md)
```

---

## 🔐 Security Requirements for Contributions

- No API keys in any committed file
- No `window._KEY` patterns in `main.jsx` for Docker deployment
- All new API integrations must go through the Nginx proxy
- Rate limiting must be added for any new external API proxy route
- New external dependencies must be reviewed for supply chain risk

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
