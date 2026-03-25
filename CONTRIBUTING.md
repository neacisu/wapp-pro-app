# Ghid de contribuție

Mulțumim că dorești să contribui la **wapp-pro-app**! Urmează pașii de mai jos.

## Flux de lucru Git

1. **Creează un branch** dintr-un issue sau task:
   ```bash
   git checkout -b work/<scurta_descriere>
   ```
2. **Fă modificările** cu commit-uri atomice și mesaje clare (vezi convenția de mai jos).
3. **Push** pe branch și **deschide un Pull Request** față de `main`.
4. PR-ul necesită cel puțin **1 aprobare** înainte de merge.
5. Nu se face `force push` pe `main`.

## Convenție mesaje de commit

Folosim [Conventional Commits](https://www.conventionalcommits.org/):

```
<tip>(<domeniu>): <descriere scurtă în română sau engleză>

[corp opțional — explică DE CE, nu CE]

[footer opțional — Closes #issue]
```

**Tipuri acceptate:**

| Tip | Când se folosește |
|-----|------------------|
| `feat` | Funcționalitate nouă |
| `fix` | Corecție bug |
| `docs` | Documentație |
| `chore` | Sarcini de mentenanță (CI, deps) |
| `refactor` | Refactorizare fără schimbare comportament |
| `test` | Adăugare/modificare teste |
| `perf` | Îmbunătățiri de performanță |
| `ci` | Modificări pipeline CI/CD |

**Exemple:**
```
feat(gateway): adaugă endpoint /instances/bulk-status
fix(proxy): corectează rotația IP la restart microsocks
docs(readme): actualizează instrucțiuni setup
```

## Reguli de cod

- **Niciodată** nu commit `.env` sau fișiere cu secrete reale.
- Shell scripts: respectă `shellcheck` (CI-ul verifică automat).
- `docker-compose.yml`: validat automat în CI.
- Modificările la `.env.*.template` necesită actualizarea documentației corespunzătoare.

## Branch protection (configurat pe GitHub)

- `main` este protejat: push direct interzis.
- PR-urile trebuie să treacă toate verificările CI.
- Minimum 1 aprobare necesară.

## Raportare probleme

Folosește template-urile din [Issues](https://github.com/neacisu/wapp-pro-app/issues/new/choose).
