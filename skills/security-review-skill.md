# Security Review Skill

## Goal

Identify and reduce security risks in AI-assisted code changes.

## Checklist

```text
[ ] No hardcoded secrets
[ ] Input validation exists
[ ] Authorization is checked
[ ] Authentication flow is safe
[ ] SQL queries are parameterized
[ ] XSS risks are handled
[ ] Sensitive data is not logged
[ ] Dependencies are justified
[ ] Error messages do not leak internals
```

## Prompt

```text
Use the Security Review Skill.
Review this diff for security issues.
Focus on secrets, authentication, authorization, input validation, SQL injection, XSS and unsafe dependencies.
Group findings by severity and suggest fixes.
```
