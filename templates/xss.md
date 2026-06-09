# XSS — Cross-Site Scripting

## Title
```
[CATEGORY] XSS in [ENDPOINT] via [PARAMETER] parameter
```

## Summary
A `[CATEGORY]` Cross-Site Scripting (XSS) vulnerability exists in `[ENDPOINT]`. User input in the `[PARAMETER]` parameter is rendered without proper sanitization.

## Severity
**MEDIUM-HIGH** (CVSS 6.1-7.1) — CWE-79

## Steps to Reproduce
1. Navigate to `[AFFECTED_PAGE]`
2. Enter the following payload in the `[PARAMETER]` field:
```
[PAYLOAD]
```
3. Observe JavaScript execution

## PoC
```
URL: [VULNERABLE_URL]
Payload: [PAYLOAD]
Response: [UNESCAPED_OUTPUT]
```

## Impact
- Session hijacking via cookie theft
- Credential phishing
- Account takeover
- Defacement

## Remediation
1. Context-aware output encoding (HTML, JS, URL, CSS)
2. Content-Security-Policy header
3. HttpOnly + Secure flags on cookies
4. Use auto-escaping template engines
