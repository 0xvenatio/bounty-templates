# Authentication Bypass

## Title
```
Authentication Bypass in [ENDPOINT] via [METHOD]
```

## Summary
An authentication bypass vulnerability allows unauthorized access to `[PROTECTED_RESOURCE]` by `[METHOD]`.

## Severity
**CRITICAL** (CVSS 9.8) — CWE-287

## Steps to Reproduce
1. Send request to `[PROTECTED_ENDPOINT]` without authentication → returns 401/403
2. Add the following header:
```
[HEADER]: [VALUE]
```
3. Observe 200 OK with full access

## Impact
- Full admin access
- Data breach
- Account takeover

## Remediation
1. Server-side authentication validation
2. Don't trust client-supplied identity headers
3. Implement proper session management
