# 01. Concepte fundamentale AI

Înainte să folosești GitHub Copilot eficient, trebuie să înțelegi câteva concepte de bază.

---

## Prompt

Un **prompt** este instrucțiunea trimisă către modelul AI.

Exemplu simplu:

```text
Create a React component for a login form.
```

Exemplu mai bun:

```text
Create a React login form using TypeScript.
Use controlled inputs.
Validate email and password.
Show error messages below each field.
Do not use external UI libraries.
```

---

## Prompt Engineering

**Prompt engineering** este procesul prin care formulezi instrucțiuni clare pentru a obține rezultate mai bune de la AI.

Un prompt bun conține:

- scopul taskului;
- contextul proiectului;
- constrângeri tehnice;
- formatul dorit al răspunsului;
- exemple, dacă sunt utile.

Formula recomandată:

```text
Task: ce vrei să facă AI-ul
Context: unde și de ce se aplică
Constraints: reguli și limitări
Output: formatul rezultatului dorit
Validation: cum se verifică rezultatul
```

---

## Token

Un **token** este o unitate de text folosită de model pentru procesare. Poate fi un cuvânt, o parte de cuvânt, un simbol sau o bucată de cod.

Modelele AI nu procesează textul exact ca oamenii. Ele îl transformă în tokeni.

De ce contează tokenii:

- fiecare model are o limită de context;
- un proiect mare poate depăși contextul disponibil;
- prompturile foarte lungi pot reduce spațiul disponibil pentru răspuns;
- contextul relevant este mai important decât contextul mult.

---

## Model

Un **model** este sistemul AI care generează răspunsul.

Modelele pot fi diferite în funcție de:

- viteză;
- calitate;
- raționament;
- capacitate de coding;
- context window;
- cost;
- disponibilitate.

Pentru coding, este important să alegi modelul potrivit pentru task:

- model rapid pentru autocomplete;
- model puternic pentru arhitectură și debugging;
- model cu context mare pentru repository-uri mari.

---

## LLM

**LLM** înseamnă **Large Language Model**.

Un LLM poate lucra cu:

- limbaj natural;
- cod;
- documentație;
- erori;
- logs;
- API-uri;
- structuri de proiect.

Un LLM nu “înțelege” codul ca un om, dar poate identifica tipare și poate genera rezultate utile pe baza contextului primit.

---

## Tipuri de asistenți AI

### 1. Chat Assistant

Răspunde la întrebări și explică concepte.

Exemple:

- ChatGPT;
- Copilot Chat în Ask Mode.

### 2. Coding Assistant

Ajută la scrierea codului.

Exemple:

- inline suggestions;
- completare de funcții;
- generare de teste.

### 3. Agent

Poate executa taskuri mai complexe:

- analizează proiectul;
- creează plan;
- modifică fișiere;
- rulează comenzi;
- verifică rezultatul.

### 4. Autonomous / Semi-autonomous Agent

Poate lucra pe taskuri mai lungi cu intervenție minimă, dar rezultatul trebuie verificat de dezvoltator.

---

## Regula de aur

AI-ul este puternic, dar nu este infailibil. Folosește-l ca partener de lucru, nu ca autoritate finală.
