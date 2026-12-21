# Web Application Security Assessment (DVWA Lab)

> Intentionally vulnerable application, tested in an isolated local lab. No real systems were tested.

## Scope
- **Target:** DVWA (Damn Vulnerable Web Application)
- **Security level tested: medium
- **Environment:** Kali Linux + Docker
- **Tools:** Burp Suite Community Edition, sqlmap
- **Date:** March 2026
- **Reference:** OWASP Top 10 2021

## Methodology
Recon → Intercept → Test → Exploit → Validate → Document

## Findings Summary

| # | Vulnerability | Severity | OWASP 2021 | Potential Business Impact | Evidence |
|---|---|---|---|---|---|
| 1 | SQL Injection | High | A03 | Full database dump, authentication bypass | [evidence/01-sqli.png](evidence/01-sqli.png) |
| 2 | Stored XSS | High | A03 | Session hijacking, account takeover | [evidence/02-xss.png](evidence/02-xss.png) |
| 3 | IDOR | High | A01 | Unauthorized access to other users' data | [evidence/03-idor.png](evidence/03-idor.png) |
| 4 | Command Injection | High | A03 | Potential server compromise | [evidence/04-cmdi.png](evidence/04-cmdi.png) |
| 5 | CSRF | Medium | A01 | Account takeover via forced password change | [evidence/05-csrf.png](evidence/05-csrf.png) |

## Remediation

| # | Vulnerability | Recommended fix |
|---|---|---|
| 1 | SQL Injection | Use prepared statements (see [/remediation/sqli_fix.php](remediation/sqli_fix.php)) |
| 2 | Stored XSS | Encode all output, and add a Content-Security-Policy header |
| 3 | IDOR | Check on the server that the logged-in user owns the requested record |
| 4 | Command Injection | Never pass user input to shell commands. If unavoidable, use a strict allow-list |
| 5 | CSRF | Add anti-CSRF tokens and set `SameSite` on session cookies |

## Limitations
This was a lab exercise on a deliberately vulnerable application. Real-world assessments require written authorization and a defined scope.
