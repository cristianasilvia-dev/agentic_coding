# Supabase Authentication Example with MCP

Acest fișier descrie un workflow conceptual pentru folosirea unui agent AI cu Supabase.

## Obiectiv

Implementarea unui flux de user authentication folosind Supabase.

## Pași

1. Citește schema existentă.
2. Identifică tabelele relevante.
3. Verifică politicile RLS.
4. Propune modificări pentru auth flow.
5. Generează cod client/server.
6. Adaugă teste.
7. Cere confirmare înainte de write operations.

## Prompt

```text
Use MCP read-only access to inspect the Supabase schema.
Identify tables related to users and profiles.
Propose an authentication implementation plan.
Do not write to the database yet.
Include RLS considerations.
```

## Atenție

Nu folosi niciodată service role keys în client-side code.

