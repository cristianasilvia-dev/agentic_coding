# 06. Agent Skills

Agent skills sunt capabilități reutilizabile pe care le poți aplica în workflow-uri AI.

---

## Ce este un skill

Un skill descrie un proces repetabil.

Exemple:

- generare documentație;
- generare teste;
- security review;
- code migration;
- accessibility audit;
- database schema review.

---

## De ce sunt utile

Skills ajută la:

- consistență;
- reutilizare;
- standardizare;
- reducerea prompturilor repetitive;
- workflow-uri mai predictibile.

---

## Exemplu: Testing Skill

```markdown
# Testing Skill

Goal: Generate meaningful tests for new or changed code.

Steps:
1. Identify changed behavior.
2. Detect edge cases.
3. Create unit tests.
4. Create integration tests where needed.
5. Run the test command if available.
6. Summarize coverage gaps.

Rules:
- Do not test implementation details.
- Prefer behavior-focused tests.
- Keep tests readable.
```

---

## Exemplu: Documentation Skill

```markdown
# Documentation Skill

Goal: Update project documentation after code changes.

Steps:
1. Inspect changed files.
2. Identify user-facing changes.
3. Update README or docs.
4. Add examples if needed.
5. Avoid documenting features that do not exist.
```

---

## Exemplu: Security Review Skill

```markdown
# Security Review Skill

Goal: Identify security risks in code changes.

Check:
- secrets exposure
- input validation
- authentication
- authorization
- SQL injection
- XSS
- dependency risks
- insecure defaults
```

---

## Cum combini skills

Pentru un feature nou:

1. Plan Skill
2. Implementation Skill
3. Testing Skill
4. Documentation Skill
5. Security Review Skill

---

## Recomandare

Scrie skills în fișiere Markdown și păstrează-le în repository pentru ca echipa să le poată îmbunătăți.
