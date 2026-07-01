# 07. Local, Background și Cloud Agents

Agenții pot rula în contexte diferite, fiecare cu avantaje și limitări.

---

## 1. Local Agent

Un local agent rulează pe mașina ta sau în editorul tău.

Avantaje:

- acces rapid la proiect;
- control mai bun;
- feedback imediat;
- potrivit pentru taskuri mici și medii.

Limitări:

- depinde de setupul local;
- poate fi limitat de resurse;
- trebuie supravegheat.

---

## 2. Background Agent

Un background agent rulează taskuri în fundal.

Exemple:

- generare documentație;
- analiză de cod;
- pregătire test coverage;
- detectare probleme;
- refactorizări pregătite pentru review.

Avantaje:

- nu blochează dezvoltatorul;
- poate lucra pe taskuri mai lungi;
- util pentru operații repetitive.

---

## 3. Cloud Agent

Un cloud agent rulează în infrastructură remote.

Avantaje:

- poate avea resurse mai mari;
- potrivit pentru repository-uri mari;
- poate lucra pe taskuri lungi;
- poate integra workflow-uri GitHub.

Riscuri:

- trebuie controlate permisiunile;
- trebuie protejate secretele;
- necesită review atent înainte de merge.

---

## 4. Când alegi fiecare tip

| Situație | Agent recomandat |
|---|---|
| explicare cod | local |
| editare mică | local |
| generare docs | background |
| refactorizare mare | cloud sau background |
| analiză security | local + cloud review |
| workflow pe PR | cloud |

---

## 5. Reguli generale

- Lucrează pe branch separat.
- Cere plan înainte de implementare.
- Rulează teste.
- Revizuiește diffurile.
- Nu acorda permisiuni write inutil.
- Păstrează logs și sumar al schimbărilor.
