# Politică de securitate

## Versiuni suportate

| Versiune | Suport securitate |
|----------|-----------------|
| `main` (latest) | ✅ Activ |

## Raportarea vulnerabilităților

**NU deschide un issue public** pentru vulnerabilități de securitate.

Trimite un email la: **neacsu.alex@gmail.com** cu subiectul `[SECURITY] wapp-pro-app`.

Include în raport:
- Descrierea vulnerabilității
- Pașii de reproducere
- Impactul potențial
- Versiunea / commit-ul afectat

Ne angajăm să răspundem în **48 de ore** și să remediem vulnerabilitățile critice în **7 zile lucrătoare**.

## Practici de securitate în proiect

- Secretele (API keys, parole, tokeni) se stochează exclusiv în **OpenBao** și se injectează la runtime — niciodată în repo.
- Fișierele `.env` reale sunt excluse prin `.gitignore`.
- Toate serviciile rulează cu privilegii minime (non-root unde posibil).
- Comunicarea inter-servicii se face exclusiv prin rețea internă (vSwitch).
- Redis accesibil doar prin TLS cu ACL dedicat per aplicație.
