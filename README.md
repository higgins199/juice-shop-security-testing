# Juice Shop Security & Performance Testing

Manual security testing and a k6 performance test against [OWASP Juice Shop](https://owasp-juice.shop/), a deliberately vulnerable web application used for training.

## What's here

- **[FINDINGS.md](FINDINGS.md)** — 5 security findings (broken access control, SQL injection, reflected XSS, weak password policy, IDOR) with severity ratings, reproduction steps, impact, and recommended fixes
- **[performance-tests/load-test.js](performance-tests/load-test.js)** — a k6 load test against the product search endpoint

## Summary

| Area tested | Result |
|---|---|
| Broken access control | 1 finding (High) |
| SQL injection | 1 finding (Critical) |
| Cross-site scripting (XSS) | 1 finding (Medium) |
| Authentication / password policy | 1 finding (Low) |
| IDOR | 1 finding (High) |
| Performance under load (20 VUs) | Passed — 100% checks, p95 142ms |

## Tools

k6, browser DevTools, manual testing

## How to run the performance test

```
k6 run performance-tests/load-test.js
```

Requires a local instance of OWASP Juice Shop running at `http://localhost:3000`.