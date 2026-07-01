# 04. Project Setup pentru Copilot

Un proiect bine organizat oferă AI-ului context mai bun.

---

## 1. De ce contează setupul proiectului

Copilot generează rezultate mai bune când proiectul are:

- structură clară;
- README complet;
- scripturi de test;
- tipuri definite;
- convenții vizibile;
- documentație tehnică;
- exemple existente.

---

## 2. Fișiere recomandate

```text
README.md
CONTRIBUTING.md
.env.example
package.json
tsconfig.json
.github/
docs/
tests/
```

---

## 3. Context

Contextul este informația pe care Copilot o poate folosi pentru task.

Surse de context:

- fișiere deschise;
- structura proiectului;
- cod existent;
- documentație;
- terminal output;
- Git diff;
- issue-uri;
- prompt files;
- instruction files.

---

## 4. Cum oferi context bun

În loc de:

```text
Add auth.
```

Folosește:

```text
Add JWT authentication to this Express TypeScript API.
Use the existing service/controller structure.
Store password hashes with bcrypt.
Add tests for login and register.
Do not modify unrelated routes.
```

---

## 5. Git și smart actions

Copilot poate ajuta la:

- explicarea diffurilor;
- generarea mesajelor de commit;
- sumarizarea PR-urilor;
- identificarea riscurilor într-un change set.

Prompt util:

```text
Review the current git diff.
Summarize the changes.
Suggest a clear conventional commit message.
Mention any risk before merging.
```

---

## 6. Prompt files

Prompt files sunt prompturi reutilizabile pentru taskuri repetitive.

Exemplu:

```markdown
# Generate API Documentation

Analyze the API routes and generate Markdown documentation.
Include:
- endpoint
- method
- request body
- response examples
- error responses
```

---

## 7. Recomandare

Înainte să folosești Agent Mode pe un proiect mare, rulează:

```bash
git status
git add .
git commit -m "checkpoint before AI changes"
```
