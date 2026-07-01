# 02. GitHub Copilot Basics

Acest capitol prezintă funcțiile de bază din GitHub Copilot.

---

## 1. Copilot Setup

Pentru a folosi GitHub Copilot ai nevoie de:

- cont GitHub;
- acces la GitHub Copilot;
- Visual Studio Code sau alt editor compatibil;
- extensia GitHub Copilot;
- extensia GitHub Copilot Chat, dacă este separată în setupul tău;
- autentificare în editor cu contul GitHub.

---

## 2. Inline Suggestions

Inline suggestions sunt completări automate care apar în timp ce scrii cod.

Exemplu:

```ts
function calculateTotal(items: CartItem[]) {
```

Copilot poate sugera corpul funcției.

Sfaturi:

- scrie nume clare pentru funcții;
- adaugă comentarii scurte înainte de cod;
- definește tipurile;
- oferă context prin fișierele deschise.

---

## 3. Inline Chat

Inline Chat permite să întrebi sau să modifici codul direct în editor.

Exemplu:


```text
Refactor this function to reduce duplication.
```


---

## 4. Chat Window

Chat Window este spațiul principal pentru întrebări mai complexe.

Poți cere:

- explicații;
- planuri;
- debugging;
- generare de teste;
- refactorizare;
- analiză de arhitectură;
- documentație.

---

## 5. Agent Mode

Agent Mode permite Copilot să lucreze mai activ asupra proiectului.

Poate:

- citi mai multe fișiere;
- propune schimbări;
- crea fișiere;
- modifica cod;
- rula comenzi;
- itera pe baza erorilor.

Prompt recomandat:

```text
Use agent mode to implement this feature.
First inspect the project structure.
Then create a plan.
After I approve the plan, modify the files.
Run tests and summarize the changes.
```

---

## 6. Model Comparison

În unele configurații, poți alege între mai multe modele.

Alege modelul în funcție de task:

| Task | Tip de model recomandat |
|---|---|
| autocomplete rapid | model rapid |
| debugging complex | model cu reasoning bun |
| refactorizare mare | model cu context mare |
| documentație | model bun la limbaj natural |
| arhitectură | model puternic la planificare |

---

## 7. Improve Prompt

Prompt vag:

```text
Fix this code.
```

Prompt bun:

```text
Analyze this file and identify bugs, edge cases and missing error handling.
Then propose a fix.
Do not change the public function signatures.
Add tests for the fixed behavior.
```

---

## 8. Chat Sessions

Chat sessions păstrează contextul conversației.

Sfaturi:

- folosește o sesiune per task major;
- nu amesteca subiecte diferite;
- resetează conversația dacă modelul devine confuz;
- sumarizează deciziile importante în prompturi noi.

---

## 9. Edit Mode

Edit Mode este util când vrei modificări directe în cod.

Exemplu:

```text
Edit this file to add input validation.
Preserve existing behavior.
Do not introduce new dependencies.
```

---

## 10. Ask Mode

Ask Mode este pentru întrebări și explicații, fără modificări directe.

Exemple:

```text
What does this class do?
```

```text
Explain this error in simple terms.
```

---

## 11. Plan Mode

Plan Mode este util înainte de implementări mari.

Exemplu:

```text
Create a migration plan for moving this project from JavaScript to TypeScript.
Include risks, order of changes and validation steps.
Do not edit files yet.
```

---

## 12. Simple Browser

În anumite contexte, Copilot poate folosi surse externe sau documentație relevantă. Pentru rezultate bune:

- cere explicit să consulte documentația proiectului;
- verifică sursele;
- nu accepta automat cod bazat pe documentație neverificată.

---

## 13. Checkpoints

Înainte de modificări mari:

```bash
git status
git add .
git commit -m "checkpoint before copilot changes"
```

Beneficii:

- poți reveni rapid;
- poți compara schimbările;
- reduci riscul de pierdere a muncii.

---

## 14. BROK

Dacă întâlnești funcții experimentale sau nume noi în ecosistemul Copilot, tratează-le ca features în evoluție. Verifică documentația oficială și disponibilitatea în contul tău înainte să le incluzi într-un workflow stabil.
