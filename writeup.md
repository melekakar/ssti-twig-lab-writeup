# Leaf Machine – SSTI (Twig) Write-up (Educational)

> This document describes an SSTI learning lab solved in a **controlled CTF environment**.
> Exploit payloads, credentials and IP addresses are intentionally **redacted**.

---

## 1. Overview
This lab focuses on understanding **Server-Side Template Injection (SSTI)** and
how insecure handling of user input in template engines can lead to severe risks.

---

## 2. Template Engines
Template engines generate dynamic HTML by combining templates with runtime data.
When user input is rendered directly inside templates, SSTI vulnerabilities may arise.

---

## 3. SSTI Methodology

### Detect
Identify input points that reflect user data back to the page (e.g. comments, search fields).

### Identify
Different template engines behave differently.
Safe arithmetic expressions can help identify the engine.

### Exploit (Conceptual)
If SSTI is confirmed, the next step is impact assessment.
Dangerous payloads are not included in this repository.

---

## 4. Detection Example (Safe)
A common safe test is:


If the output is `49`, the expression is evaluated server-side.

---

## 5. Twig vs Jinja2 Identification
Another behavioral check:


Observed behavior in this lab matched **Twig** template engine characteristics.

---

## 6. Impact Analysis (Redacted)
In a controlled lab, SSTI may allow:
- server-side code execution
- access to application configuration files
- exposure of database connection details

All sensitive data has been removed.

---

## 7. Lessons Learned
- Never render untrusted input directly in templates
- Identify template engines carefully
- Always report findings responsibly

---

## 8. Mitigation Recommendations
- Proper output encoding
- Disable dangerous template functions
- Apply strict input validation
- Use least-privilege configuration
