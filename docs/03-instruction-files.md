# 03. Instruction Files

Instruction files sunt fișiere prin care îi spui lui Copilot cum să se comporte într-un proiect.

Ele ajută la consistență și reduc nevoia de a repeta aceleași reguli în fiecare prompt.

---

## 1. De ce sunt importante

Fără instrucțiuni, AI-ul trebuie să ghicească stilul proiectului.

Cu instrucțiuni, poate respecta reguli precum:

- folosește TypeScript;
- scrie teste;
- respectă arhitectura existentă;
- nu introduce dependențe noi fără motiv;
- nu modifica fișiere sensibile;
- actualizează documentația.

---

## 2. Tipuri de instruction files

### Copilot instructions file

Reguli generale pentru repository.

Exemplu de conținut:

```markdown
# Copilot Instructions

- Use TypeScript for all new code.
- Prefer small functions.
- Add tests for new behavior.
- Do not modify public APIs without explaining why.
- Follow the existing folder structure.
```

### Custom instructions file

Reguli personale sau de echipă.

Exemplu:

```markdown
# Custom Instructions

- Explain the reasoning before large changes.
- Prefer readability over clever code.
- Avoid adding dependencies unless necessary.
- Use Romanian comments only when the existing project uses Romanian.
```

### Agent instruction file

Reguli pentru Agent Mode.

Exemplu:

```markdown
# Agent Instructions

Before editing:
1. Inspect the repository.
2. Identify affected files.
3. Create an implementation plan.

During editing:
1. Make small changes.
2. Run tests after each major step.
3. Do not delete files without confirmation.

After editing:
1. Summarize changes.
2. Mention tests run.
3. List remaining risks.
```

---

## 3. Reguli bune pentru instruction files

Instrucțiunile trebuie să fie:

- clare;
- scurte;
- verificabile;
- specifice proiectului;
- fără contradicții.

Evita:

```text
Write perfect code.
```

Preferă:

```text
Add unit tests for new business logic and keep functions under 50 lines where practical.
```

---

## 4. Exemplu complet

```markdown
# Repository AI Instructions

## Stack
- TypeScript
- Node.js
- Express
- PostgreSQL

## Code Style
- Use async/await.
- Use explicit return types for exported functions.
- Keep functions small and testable.

## Testing
- Add unit tests for new services.
- Add integration tests for API endpoints.

## Security
- Never hardcode secrets.
- Validate user input.
- Use parameterized SQL queries.

## Workflow
- Plan before editing.
- Summarize all changed files.
- Run tests if available.
```

---

## 5. Greșeli frecvente

- instrucțiuni prea generale;
- instrucțiuni contradictorii;
- fișiere neactualizate;
- reguli care nu reflectă proiectul real;
- reguli prea lungi, greu de urmat.

---

## 6. Recomandare

Păstrează instruction files în repository și actualizează-le când se schimbă standardele proiectului.
