<div align="center">

# 📝 Bug Bounty Report Templates

**Ready-to-use templates for common vulnerability types**

*Copy → Customize → Submit → Get Paid 💰*

[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/0xvenatio/bounty-templates?style=flat-square)](https://github.com/0xvenatio/bounty-templates)

</div>

---

## 📋 Templates

| Vuln | Severity | Avg Bounty | Template |
|------|----------|-----------|----------|
| 🔓 IDOR | HIGH | $500-$5,000 | [View](templates/idor.md) |
| 🔍 XSS | MEDIUM-HIGH | $150-$3,000 | [View](templates/xss.md) |
| 🌐 SSRF | HIGH | $1,000-$10,000 | [View](templates/ssrf.md) |
| 💉 SQLi | CRITICAL | $1,000-$10,000 | [View](templates/sqli.md) |
| 🔀 Open Redirect | MEDIUM | $50-$500 | [View](templates/redirect.md) |
| 🔐 Auth Bypass | CRITICAL | $2,000-$20,000 | [View](templates/auth-bypass.md) |
| ⚙️ Misconfig | LOW-MEDIUM | $50-$1,000 | [View](templates/misconfig.md) |

## 📊 Severity Guide

| Severity | CVSS | Bounty Range | Examples |
|----------|------|-------------|----------|
| 🔴 Critical | 9.0-10.0 | $2K-$50K+ | RCE, SQLi, Auth Bypass, Account Takeover |
| 🟠 High | 7.0-8.9 | $500-$5K | SSRF, Stored XSS, IDOR with data leak |
| 🟡 Medium | 4.0-6.9 | $150-$1K | Reflected XSS, Open Redirect, CSRF |
| 🔵 Low | 0.1-3.9 | $50-$250 | Missing headers, Info disclosure |
| ⚪ Info | 0.0 | $0 | Verbose errors, Version disclosure |

## ✍️ Writing Tips

1. **Be specific** — exact URLs, exact payloads, exact responses
2. **Show impact** — what can an attacker actually do?
3. **Keep it concise** — reviewers read hundreds of reports
4. **Include screenshots** — a picture is worth 1000 words
5. **Suggest a fix** — shows you understand the issue
6. **Don't exaggerate** — honest severity = trust = faster acceptance

## 📁 Structure

```
templates/
├── idor.md              # IDOR report template
├── xss.md               # XSS report template
├── ssrf.md              # SSRF report template
├── sqli.md              # SQL Injection template
├── redirect.md          # Open Redirect template
├── auth-bypass.md       # Authentication Bypass template
└── misconfig.md         # Security Misconfiguration template
```

## 📄 License

[MIT License](LICENSE)

---

<div align="center">

**Built by [@0xvenatio](https://github.com/0xvenatio)**

</div>
