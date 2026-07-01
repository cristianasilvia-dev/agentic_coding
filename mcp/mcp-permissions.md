# MCP Permissions

Permisiunile MCP trebuie tratate cu atenție.

## Read-only

Potrivit pentru:

- citire schema DB;
- citire documentație;
- analiză fișiere;
- generare raport.

## Write

Potrivit doar când agentul trebuie să modifice ceva:

- creare fișiere;
- update records;
- creare issue;
- modificare configurații.


## Prompt de control

```text
You have read-only access unless I explicitly approve write actions.
Before any write action, explain what will change and why.
Do not perform destructive actions without confirmation.
```
