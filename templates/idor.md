# IDOR — Insecure Direct Object Reference

## Title
```
IDOR in [ENDPOINT] allows access to other users' [DATA_TYPE]
```

## Summary
An Insecure Direct Object Reference (IDOR) vulnerability exists in `[ENDPOINT]`. By modifying the `[PARAMETER]` parameter, an authenticated user can access `[SENSITIVE_DATA]` belonging to other users without authorization.

## Severity
**HIGH** (CVSS 7.5) — CWE-639

## Steps to Reproduce
1. Log in as User A (victim) and create `[RESOURCE]` → note ID: `[VICTIM_ID]`
2. Log in as User B (attacker) with a separate account
3. Send the following request:
```
GET [ENDPOINT]?[PARAMETER]=[VICTIM_ID] HTTP/1.1
Host: [TARGET]
Authorization: Bearer [ATTACKER_TOKEN]
```
4. Observe that User A's data is returned

## Impact
- Access any user's `[SENSITIVE_DATA]` by iterating through IDs
- Enumerate all users and their data
- Affects all `[USER_COUNT]`+ users

## Remediation
1. Verify the authenticated user owns the requested resource
2. Use UUIDs instead of sequential IDs
3. Add server-side authorization checks on all object access
