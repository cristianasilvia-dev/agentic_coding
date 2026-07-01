# 05. Custom Agents

Custom agents sunt agenți specializați pentru taskuri repetitive sau complexe.

---

## Ce este un custom agent

Un custom agent este un set de instrucțiuni, roluri și reguli care transformă AI-ul într-un specialist.

Exemple:

- documentation writer;
- code reviewer;
- accessibility reviewer;
- test generator;
- security reviewer;
- migration assistant.

---

## 1. Documentation Writer Agent

Scop:

- scrie README;
- creează API docs;
- actualizează changelog;
- explică arhitectura.

Prompt de bază:

```text
Act as a documentation writer.
Analyze this repository and create clear developer documentation.
Use Markdown.
Include setup steps, architecture overview, scripts and examples.
Do not invent features that are not present in the code.
```

---

## 2. Code Review Agent

Scop:

- identifică buguri;
- verifică securitatea;
- evaluează lizibilitatea;
- observă probleme de arhitectură;
- propune schimbări.

Prompt:

```text
Act as a senior code reviewer.
Review the current diff.
Focus on correctness, security, performance and maintainability.
Group comments by severity.
Do not rewrite the code unless asked.
```

---

## 3. Accessibility Reviewer Agent

Scop:

- verifică semantic HTML;
- detectează probleme de contrast;
- verifică navigarea cu tastatura;
- identifică lipsa labelurilor;
- propune îmbunătățiri WCAG.

Prompt:

```text
Act as an accessibility reviewer.
Review this UI component for WCAG issues.
Check keyboard navigation, aria attributes, labels, focus states and semantic HTML.
Return issues with severity and suggested fixes.
```

---

## 4. Cum creezi un agent bun

Include:

- rol clar;
- scop;
- input așteptat;
- output așteptat;
- reguli;
- criterii de validare;
- exemple.

Template:

```text
Role: You are a [specialist].
Goal: Your goal is to [objective].
Context: The project uses [stack].
Rules: Follow these constraints: [rules].
Output: Return [format].
Validation: Check [criteria].
```

---

## 5. Reguli de siguranță pentru agenți

- Nu rula agenți pe branch principal fără checkpoint.
- Nu permite modificări masive fără plan.
- Nu accepta cod fără review.
- Nu oferi acces write la tool-uri externe fără motiv.
- Nu expune secrete în prompturi.
