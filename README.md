# wapp-pro-app

Platformă self-hosted pentru gestionarea numerelor **WhatsApp Business App** prin [Evolution API v2.3.7](https://github.com/EvolutionAPI/evolution-api), integrată nativ în infraq.app.

## Arhitectură

- **LXC dedicat** (ID 105) pe `hz.215` (Proxmox cluster) — 10 GB RAM, 4 vCPU, 50 GB disk
- **Izolare IP**: fiecare instanță WhatsApp iese prin IP public distinct, max 2 numere per IP, 11 /24-uri distincte → **22 numere simultane**
- **Proxy SOCKS5** nativ în Evolution API (microsocks per nod)

## Stack tehnologic (pinnned Martie 2026)

| Layer | Tehnologie |
|-------|-----------|
| Runtime | Node.js 24 LTS + pnpm 10 |
| Backend | Fastify 5, Drizzle ORM, BullMQ 5, Socket.IO 4 |
| Frontend | Next.js 16, React 19, TailwindCSS 4, TanStack Query 5 |
| Baze de date | PostgreSQL 18.2 (shared), Redis 8.6.0 (shared, TLS) |
| Auth | Zitadel OIDC |
| Secrets | OpenBao 2.5.0 |
| Reverse proxy | Traefik v3 (shared orchestrator) |

## Structura repo

```
evolution-wapp/          # Deployment Evolution API
  docker-compose.yml     # Stack principal
  .env.*.template        # Șabloane variabile de mediu (fără secrete)
  deploy/
    haproxy/             # Configurație HAProxy proxy mesh
    configs/microsocks/  # Servicii systemd microsocks (SOCKS5 per IP)
  scripts/               # Scripturi deployment și verificare
etapa*.plan.md           # Planuri de implementare etape
wapp_pro_app.md          # Document master arhitectură
```

## Setup rapid

```bash
# 1. Clonează repo-ul
git clone git@github.com:neacisu/wapp-pro-app.git
cd wapp-pro-app

# 2. Copiază și completează variabilele de mediu
cp evolution-wapp/.env.evolution.template evolution-wapp/.env.evolution
cp evolution-wapp/.env.gateway.template evolution-wapp/.env.gateway
# editează valorile din cele două fișiere .env

# 3. Rulează stack-ul
cd evolution-wapp
docker compose up -d
```

## Contribuții

Vezi [CONTRIBUTING.md](CONTRIBUTING.md).

## Securitate

Pentru raportarea vulnerabilităților, citește [SECURITY.md](SECURITY.md).

## Licență

Proprietar — Neacsu Alex / infraq.app
