# Cloud Agent Workflow

## Când îl folosești

- feature complex;
- refactorizare mare;
- repository mare;
- taskuri care pot deveni PR-uri.

## Pași

```text
1. Creează branch separat
2. Cere plan
3. Permite implementarea controlată
4. Rulează teste
5. Primește sumar
6. Review uman
7. Merge doar după validare
```

## Prompt

```text
Create a pull request for adding role-based access control.
First inspect the repository and create a plan.
Implement the smallest safe change set.
Add tests and documentation.
Summarize security considerations.
```
