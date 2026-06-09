# SQLi — SQL Injection

## Title
```
SQL Injection in [ENDPOINT] via [PARAMETER] parameter
```

## Summary
A SQL Injection vulnerability exists in `[ENDPOINT]`. The `[PARAMETER]` parameter is vulnerable to `[TECHNIQUE]` SQL injection.

## Severity
**CRITICAL** (CVSS 9.8) — CWE-89

## Steps to Reproduce
1. Send the following request:
```
GET [ENDPOINT]?[PARAMETER]=[PAYLOAD] HTTP/1.1
Host: [TARGET]
```
2. Observe database error / delayed response

## PoC
```
Payload: [SQL_PAYLOAD]
Response: [ERROR_OR_DELAY]
```

## Impact
- Full database dump
- Authentication bypass
- Data modification/deletion
- Potential RCE via xp_cmdshell

## Remediation
1. Parameterized queries (prepared statements)
2. Input validation and whitelisting
3. Least privilege database accounts
4. WAF deployment
