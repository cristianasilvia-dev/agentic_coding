# 10. AI Code Security

AI-ul poate accelera dezvoltarea, dar poate introduce și riscuri. Responsabilitatea finală rămâne la dezvoltator.

---

## 1. API Keys și secrete

Nu pune niciodată în cod:

- API keys;
- access tokens;
- passwords;
- private keys;
- database URLs reale;
- service role keys.

Folosește:

- `.env` local;
- `.env.example` fără valori reale;
- GitHub Secrets;
- secret managers;
- variabile de mediu în CI/CD.

Exemplu bun:

```env
SUPABASE_URL=your-supabase-url
SUPABASE_ANON_KEY=your-anon-key
```

---

## 2. Secret scanning

Verifică repository-ul pentru secrete înainte de push.


---

## 3. Dependabot

Dependabot ajută la identificarea dependențelor vulnerabile și propune update-uri.

Recomandări:

- activează Dependabot alerts;
- verifică PR-urile generate;
- rulează testele după update;
- nu ignora vulnerabilitățile critice.

---

## 4. Security Agent

Un security agent poate verifica:

- SQL injection;
- XSS;
- CSRF;
- autentificare;
- autorizare;
- expunere secrete;
- dependențe vulnerabile;
- erori de configurare.

Prompt:

```text
Act as a security reviewer.
Review the current diff for security risks.
Focus on secrets, authentication, authorization, input validation, SQL injection and XSS.
Group findings by severity.
Suggest concrete fixes.
```

---

## 5. Probleme frecvente în cod generat de AI

- validare insuficientă;
- gestionare slabă a erorilor;
- lipsă rate limiting;
- permisiuni prea largi;
- query-uri nesigure;
- logging de date sensibile;
- teste superficiale;
- dependențe inutile.

---

## 6. Regula finală

Nu face merge la cod generat de AI fără:

1. review uman;
2. teste;
3. verificare security;
4. verificare diff;
5. validare manuală pentru fluxurile critice.
