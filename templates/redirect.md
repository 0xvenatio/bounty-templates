# Open Redirect

## Title
```
Open Redirect in [ENDPOINT] via [PARAMETER] parameter
```

## Summary
An Open Redirect vulnerability exists in `[ENDPOINT]`. The `[PARAMETER]` parameter accepts arbitrary URLs without validation.

## Severity
**MEDIUM** (CVSS 5.4) — CWE-601

## Steps to Reproduce
1. Visit: `[MALICIOUS_URL]`
2. Observe automatic redirect to `[EVIL_DOMAIN]`

## Impact
- Phishing attacks using trusted domain
- OAuth token theft
- Reputation damage

## Remediation
1. Validate redirect URLs against a whitelist
2. Only allow relative paths or same-origin URLs
3. Use server-side redirect mapping
