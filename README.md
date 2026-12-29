# Mehran Parvizi

**Web Application Security · Burp Suite · Linux · Python**

I test web applications in authorized labs and document every finding so it can be reproduced: raw HTTP, root cause, impact, remediation.

---

## What I can do — with evidence

| Skill | Proof |
|---|---|
| Access control: IDOR, missing server-side authorization, vertical escalation | [Lab 01](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/01-unprotected-admin-functionality.md) · [Lab 03](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/03-user-id-controlled-by-parameter.md) · [idor-demo](https://github.com/Mehran-parvizi/idor-demo) |
| Authentication: username enumeration via body, status, timing | [Lab 02](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/02-username-enumeration.md) · [Lab 04](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/04-username-enumeration-subtle-responses.md) · [Lab 05](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/05-username-enumeration-response-timing.md) |
| Cross-site scripting: reflected, stored, DOM-based | [Lab 06](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/06-reflected-xss-html-context.md) · [Lab 07](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/07-stored-xss-html-context.md) · [Lab 14](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/14-dom-xss-document-write.md) |
| SQL injection: hidden data, authentication bypass | [Lab 08](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/08-sqli-where-clause-hidden-data.md) · [Lab 09](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/09-sqli-login-bypass.md) |
| CSRF, SSRF, file upload, command injection, business logic | [Lab 10](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/10-csrf-no-defenses.md) · [Lab 11](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/11-ssrf-basic-local-server.md) · [Lab 12](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/12-file-upload-rce-web-shell.md) · [Lab 13](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/13-os-command-injection-simple.md) · [Lab 15](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/15-business-logic-client-side-controls.md) |
| Advanced: JWT algorithm confusion, SSTI, polyglot file upload | [Lab 16](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/16-file-upload-polyglot-web-shell.md) · [Lab 17](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/17-jwt-algorithm-confusion.md) · [Lab 18](https://github.com/Mehran-parvizi/web-security-learning/blob/main/portswigger-labs/18-ssti-handlebars.md) |
| HTTP analysis with Burp Suite (Repeater, Intruder) | every writeup |
| Python tooling | [websec-cli](https://github.com/Mehran-parvizi/websec-cli) · [websec-toolkit](https://github.com/Mehran-parvizi/websec-toolkit) |
| Research and analysis | [security-research](https://github.com/Mehran-parvizi/security-research) |
| Reporting: CVSS, root cause, remediation | all reports |

## Featured repositories

- **[web-security-learning](https://github.com/Mehran-parvizi/web-security-learning)** — 18 lab writeups with full HTTP evidence, CVSS scoring and remediation guidance.
- **[websec-cli](https://github.com/Mehran-parvizi/websec-cli)** — command-line toolkit for web security checks, with tests and CI.
- **[security-research](https://github.com/Mehran-parvizi/security-research)** — research notes, including SSRF filter bypass techniques.
- **[idor-demo](https://github.com/Mehran-parvizi/idor-demo)** — minimal Flask app demonstrating an IDOR vulnerability and its fix.

## Currently learning

- Practitioner and Expert PortSwigger labs
- API security testing
- Python automation for recon

## Security research

- Reported SSRF guard bypass in Mealie (GHSA-5gmf-vwff-4xjp, High) — pending disclosure.

## Contact

- Email: mehranparvizi57@gmail.com
