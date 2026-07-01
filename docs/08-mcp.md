# 08. MCP - Model Context Protocol

MCP înseamnă **Model Context Protocol**.

Este un protocol care permite asistenților AI să se conecteze la tool-uri externe într-un mod standardizat.

---

## De ce contează MCP

Fără MCP, fiecare integrare AI-tool trebuie construită separat.

Cu MCP, agentul poate accesa, în funcție de permisiuni:

- fișiere;
- baze de date;
- API-uri;
- sisteme interne;
- documentație;
- servicii cloud;
- tool-uri de development.

---

## Exemple de utilizare

- citește schema unei baze de date;
- generează SQL pe baza tabelelor existente;
- verifică documentația API;
- creează issue-uri;
- citește logs;
- actualizează resurse externe.

---

## Read permissions

Permisiunile de citire permit agentului să vadă date.

Exemple:

- listare tabele;
- citire schema;
- citire fișiere;
- citire documentație.

Riscuri:

- expunere date sensibile;
- acces la informații confidențiale;
- context prea larg.

---

## Write permissions

Permisiunile de scriere permit agentului să modifice date.

Exemple:

- update în bază de date;
- creare fișiere;
- modificare configurații;
- trimitere requesturi către API-uri.

Riscuri:

- modificări nedorite;
- corupere date;
- ștergere accidentală;
- acțiuni greu de inversat.

---

## Principiul minimului privilegiu

Acordă agentului doar permisiunile necesare pentru task.

Exemplu:

```text
Task: generate SQL documentation
Permission needed: read schema
Permission not needed: write database
```

---

## MCP + Supabase

Un workflow posibil:

1. Agentul citește schema Supabase.
2. Identifică tabelele pentru users, profiles și sessions.
3. Propune politici RLS.
4. Generează cod pentru autentificare.
5. Creează teste pentru fluxul de login.
6. Cere confirmare înainte de orice write operation.

---

## Recomandare

Folosește MCP doar cu reguli clare:

- separă read de write;
- cere confirmare pentru operații destructive;
- loghează acțiunile;
- testează în development înainte de production;
- nu expune chei sau tokeni în prompt.
