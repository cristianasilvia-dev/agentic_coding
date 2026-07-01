# 09. Workflow: Local, Background și Cloud Agent

Acest capitol prezintă workflow-uri practice pentru lucrul cu agenți AI.

---

## Workflow general

```text
1. Definește taskul
2. Oferă context
3. Cere plan
4. Revizuiește planul
5. Execută modificări
6. Rulează teste
7. Cere sumar
8. Fă code review
9. Commit / PR
```

---

## Workflow local

Potrivit pentru:

- bug fix mic;
- refactorizare locală;
- explicare cod;
- generare test pentru o funcție.

Prompt:

```text
Inspect this file and explain the issue.
Then propose a minimal fix.
Do not edit other files.
After the fix, suggest tests.
```

---

## Workflow background

Potrivit pentru:

- documentație;
- code review;
- analiză statică;
- pregătire taskuri.

Prompt:

```text
Analyze the repository in the background and identify documentation gaps.
Create a prioritized list of files that need updates.
Do not edit files yet.
```

---

## Workflow cloud

Potrivit pentru:

- feature mare;
- refactorizare multi-file;
- migrare framework;
- analiză mare de repository.

Prompt:

```text
Use a cloud agent workflow to analyze this repository and prepare a pull request for adding role-based access control.
First create a plan.
Then implement on a separate branch.
Run tests.
Summarize changed files and security considerations.
```

---

## Workflow recomandat pentru feature nou

```text
Feature request
   ↓
Plan Mode
   ↓
Agent Mode implementation
   ↓
Testing Skill
   ↓
Documentation Skill
   ↓
Security Review Skill
   ↓
Pull Request
```

