# Web Application Security Assessment (DVWA Lab)

> Intentionally vulnerable application, tested in an isolated local lab. No real systems were tested.

## Scope
- **Target:** DVWA (Damn Vulnerable Web Application)
- **Security level tested:** Low
- **Environment:** Kali Linux + Docker
- **Tools:** Burp Suite Community Edition, sqlmap
- **Date:** March 2026
- **Reference:** OWASP Top 10 2021

## Methodology
Recon → Intercept → Test → Exploit → Validate → Document

## Findings Summary

| # | Vulnerability | Severity | OWASP 2021 | Potential Business Impact | Evidence |
|---|---|---|---|---|---|
| 1 | SQL Injection | High | A03 Injection | Full database dump, authentication bypass | [Screenshot 2](SCREENSHOT%20%232.png) |
| 2 | Stored XSS | High | A03 Injection | Session hijacking, account takeover | [Screenshot 3](SCREENSHOT%20%233.png) |
| 3 | Command Injection | High | A03 Injection | Potential server compromise | [Screenshot 5](SCREENSHOT%20%235.png) |
| 4 | CSRF | Medium | A01 Broken Access Control | Account takeover via forced password change | [Screenshot 7](SCREENSHOT%20%237.png) |

## Finding Details

### 1. SQL Injection (High)
- **What I did:** entered `' OR '1'='1` in the User ID field, then `' UNION SELECT user, password FROM users#`.
- **Result:** the application returned every user, followed by usernames and password hashes.
- **Evidence:** [bypass](SCREENSHOT%20%231.png), [data dump](SCREENSHOT%20%232.png)

### 2. Stored XSS (High)
- **What I did:** submitted `<script>alert('XSS')</script>` in the guestbook message field.
- **Result:** the script was saved and runs for every visitor who loads the page.
- **Evidence:** [Screenshot 3](SCREENSHOT%20%233.png)

### 3. Command Injection (High)
- **What I did:** added a second command after the IP address in the ping form.
- **Result:** the server ran it and returned the contents of `/etc/passwd`.
- **Evidence:** [Screenshot 5](SCREENSHOT%20%235.png)

### 4. CSRF (Medium)
- **What I did:** built a local page ("You won a prize") whose button sends a password-change request to the application.
- **Result:** the admin password was changed without the user entering it. The request is a plain GET with the new password in the URL.
- **Evidence:** [forged request](SCREENSHOT%20%237.png), [attack page](SCREENSHOT%20%236.png)

## Remediation

| # | Vulnerability | Recommended fix |
|---|---|---|
| 1 | SQL Injection | Use prepared statements. See [sqli_fix.php](remediation/sqli_fix.php) and the [code comparison](SCREENSHOT%20%238.png) |
| 2 | Stored XSS | Encode all output and add a Content-Security-Policy header |
| 3 | Command Injection | Never pass user input to shell commands. If unavoidable, use a strict allow-list |
| 4 | CSRF | Add anti-CSRF tokens, use POST instead of GET, and set `SameSite` on session cookies |

## Limitations
This was a lab exercise on a deliberately vulnerable application at the lowest security level. Real-world assessments require written authorization and a defined scope.
