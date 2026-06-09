# SSRF — Server-Side Request Forgery

## Title
```
SSRF via [ENDPOINT] allows access to internal services / cloud metadata
```

## Summary
A Server-Side Request Forgery (SSRF) vulnerability exists in `[ENDPOINT]`. The `[PARAMETER]` parameter accepts arbitrary URLs, allowing internal network access.

## Severity
**HIGH** (CVSS 8.6) — CWE-918

## Steps to Reproduce
1. Send the following request:
```
POST [ENDPOINT] HTTP/1.1
Host: [TARGET]
Content-Type: application/json

{"[PARAMETER]": "http://169.254.169.254/latest/meta-data/"}
```
2. Observe internal data in response

## Impact
- Access cloud metadata (AWS/GCP/Azure credentials)
- Read local files (file:///etc/passwd)
- Scan internal network
- Pivot to internal services

## Remediation
1. Whitelist allowed URLs/domains
2. Block internal IP ranges (10.x, 172.16.x, 192.168.x, 169.254.x)
3. Disable file://, gopher://, dict:// schemes
