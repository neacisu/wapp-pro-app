---
name: WappPro Etapa 0+1
overview: "Plan Etapa 0+1 WAPP Pro. Repo internalCMDB ≠ repo aplicație WAPP Pro (doar artefacte infra + CMDB). Bundle WAPP: staging în director temp → transfer LXC; pe LXC fără git clone monorepo, doar /opt/stacks/evolution-wapp/ + daemon-e (internalcmdb-agent, Promtail). 9 sprint-uri, 83 task-uri + 20 smoke."
todos:
  - id: 0.1.1
    content: SSH pe hz.215, rulează pct status 105 — confirmă LXC oprit și container normal (nu template). Raportează exact output-ul.
    status: completed
  - id: 0.1.2
    content: "Pe hz.215: pct config 105 — citește complet config-ul. Documentează: storage (hdd-archive vs local), features actuale, cores/RAM, network, unprivileged status."
    status: completed
  - id: 0.1.3
    content: "Pe hz.215: pvesm status — verifică storage 'local' (NVMe) există și are >50GB liber."
    status: completed
  - id: 0.1.4
    content: "Pe hz.215: ip addr show vmbr4000 — confirmă bridge VLAN 4000 activ. Dacă nu există, raportează BLOCKER."
    status: completed
  - id: 0.1.5
    content: "Pe hz.215: ping -c1 10.0.1.105 — TREBUIE să eșueze (IP neocupat). Dacă răspunde, raportează BLOCKER (altcineva folosește IP-ul)."
    status: completed
  - id: 0.1.6
    content: "Raport audit 0.1: tabel PASS/FAIL pentru fiecare verificare. Listează toate delta-urile față de premisele din docs/wapp_pro_app.md."
    status: completed
  - id: 0.2.1
    content: "SSH pe orchestrator: docker exec redis-shared redis-cli PING — confirmă Redis online. Apoi ACL LIST — documentează dacă user 'wapp' există deja."
    status: completed
  - id: 0.2.2
    content: "Pe orchestrator: docker exec redis-shared redis-cli -n 8 DBSIZE + -n 9 DBSIZE — confirmă DB 8 și 9 goale (0 keys)."
    status: completed
  - id: 0.2.3
    content: "Pe orchestrator: curl -sk https://s3cr3ts.neanelu.ro/v1/sys/health — confirmă OpenBao initialized și unsealed. Documentează versiune."
    status: completed
  - id: 0.2.4
    content: curl -s https://pa55words.neanelu.ro/.well-known/openid-configuration — confirmă Zitadel accesibil, documentează issuer URL exact.
    status: completed
  - id: 0.2.5
    content: "SSH pe postgres-main (10.0.1.107): psql -U postgres -c '\\l' — documentează DB-uri existente. Verifică dacă evolution_api sau evolution_wapp există deja."
    status: completed
  - id: 0.2.6
    content: "Pe postgres-main: SHOW listen_addresses; + cat pg_hba.conf | grep 10.0.1 — documentează dacă permite conexiuni de la 10.0.1.105."
    status: completed
  - id: 0.2.7
    content: "Pe postgres-main: df -h — verifică spațiu disk suficient pentru 2 baze de date noi."
    status: completed
  - id: 0.2.8
    content: curl http://10.0.1.10:49001/health + curl http://10.0.1.10:49002/health — confirmă LLM reasoning + fast disponibile.
    status: completed
  - id: 0.2.9
    content: "Identificare locație HAProxy: SSH pe hz.247, găsește config file (haproxy.cfg sau include dir), documentează structura (monolithic vs includes), verifică porturile 26000-26013 nu sunt deja alocate."
    status: completed
  - id: 0.2.10
    content: "Raport audit 0.2: tabel PASS/FAIL pentru fiecare serviciu shared. Listează probleme și acțiuni necesare."
    status: completed
  - id: 0.3.1
    content: "De pe un LXC existent pe VLAN 4000 (ex: postgres-main): dig redis.infraq.app, dig s3cr3ts.neanelu.ro, dig pa55words.neanelu.ro — confirmă DNS rezolvă."
    status: completed
  - id: 0.3.2
    content: "Pe orchestrator: verifică Traefik nu are rute /wapp/: ls /opt/traefik/dynamic/ + grep -r wapp /opt/traefik/dynamic/ — trebuie să nu returneze nimic."
    status: completed
  - id: 0.3.3
    content: "Pe hz.247: ss -tlnp | grep -E '2600[0-9]|2601[0-3]' — confirmă porturile 26000-26013 nu sunt deja bind-uite."
    status: completed
  - id: 0.4.1
    content: "Pe hz.215: vzdump 105 --storage hdd-archive --compress zstd --mode stop — backup complet LXC 105 (Cerniq-prod) pe HDD archive. Verifică backup creat cu ls -la."
    status: completed
  - id: 0.5.1
    content: "Pe orchestrator: generare 5 secrete cu openssl rand -hex 32: evolution-api-key, webhook-internal-secret, pg-evo-api-password, pg-evo-wapp-password, redis-wapp-password. Salvare în /root/.wapp-credentials.env chmod 600."
    status: completed
  - id: 0.6.0
    content: "Documentare și respectare flux STAGING→LXC: (1) STAGING=$(mktemp -d /tmp/wapp-pro-staging-XXXXXX) pe mașina care face deploy (stație/orchestrator). (2) După ce fișierele din deploy/wapp-pro-app/ există în repo (0.6.7–0.6.12), copiere în STAGING: structură identică (docker-compose.yml, .env.*.template, scripts/). (3) Verificare în STAGING (ls, diff față de sursă). (4) Transfer unic către LXC: rsync -avz $STAGING/ wapp-pro-app:/opt/stacks/evolution-wapp/ — NU rsync întreg repo internalCMDB. (5) rm -rf $STAGING după transfer reușit + smoke parțial. Interdicție: git clone sau working copy internalCMDB pe wapp-pro-app. Pe LXC, daemon-e systemd native (în afară de docker): internalcmdb-agent + Promtail — fără arbore sursă gateway/workers/admin pe disc."
    status: completed
  - id: 0.6.1
    content: "Creare deploy/orchestrator/evolution-wapp.yml — Traefik dinamic: router wapp-admin (Host infraq.app && PathPrefix /wapp/ && !PathPrefix /wapp/v1/), router wapp-gateway (Host infraq.app && PathPrefix /wapp/v1/), 2 services (HAProxy VIP 10.0.1.10:26011 și 10.0.1.10:26010), middlewares rateLimit (50/s burst 100) + securityHeaders (X-Frame-Options DENY, HSTS, nosniff). Conținut EXACT din doc secțiunea 10.4 linii 2127-2173."
    status: completed
  - id: 0.6.2
    content: "mkdir -p deploy/haproxy/ (directorul NU există în repo). Apoi creare deploy/haproxy/wapp-pro-app.cfg — 4 perechi frontend/backend HAProxy: 26010→10.0.1.105:26001 (timeout server 86400s pentru WebSocket), 26011→10.0.1.105:26002, 26012→10.0.1.105:26000, 26013→10.0.1.105:26004. Format identic cu fragmentele HAProxy existente în infra."
    status: completed
  - id: 0.6.3
    content: "Modificare deploy/observability/prometheus/prometheus.yml — adăugare 3 scrape jobs la final: evo-wapp-gateway (10.0.1.10:26010, path /internal/metrics), evo-wapp-workers (10.0.1.10:26013, path /health), evo-wapp-core (10.0.1.10:26012, path /metrics). PLUS adăugare 10.0.1.105 la target-urile blackbox-icmp existente (linia ~207) pentru monitorizare ICMP reachability LXC."
    status: completed
  - id: 0.6.4
    content: Modificare mesh_keys.py — adăugare ('wapp-pro-app', '10.0.1.105', 'hz.215') în PROXIED_NODES (linia 130). Actualizare comentariu LXC placement hz.215 dacă există.
    status: completed
  - id: 0.6.5
    content: Creare deploy/configs/agents/lxc-wapp-pro-app.toml — host_code='lxc-wapp-pro-app', colectoare identice cu lxc-postgres-main.toml (fără secțiune [lxc], fără docker_state).
    status: completed
  - id: 0.6.6
    content: Modificare deploy/configs/agents/hz-215.toml — pe linia 5 schimbă '105 (Cerniq-prod)' în '105 (wapp-pro-app)' în comentariul LXC guests.
    status: completed
  - id: 0.6.7
    content: Creare deploy/wapp-pro-app/docker-compose.yml — 4 services exact din doc secțiunea 10.1 linii 1920-2022 (evo-wapp-core cu mem_limit 6g, evo-wapp-gateway cu mem_limit 1g, evo-wapp-workers cu mem_limit 1g, wapp-admin cu mem_limit 256m). Volume evo-instances, network wapp-internal bridge. Healthchecks, logging json-file cu rotation, port binds pe 10.0.1.105.
    status: completed
  - id: 0.6.8
    content: Creare deploy/wapp-pro-app/.env.evolution.template — conținut EXACT din doc secțiunea 10.2 linii 2029-2087 cu ${BAO:...} placeholders. Include SERVER_PORT=7780, toate WEBHOOK_EVENTS, CONFIG_SESSION_PHONE_ALWAYS_ONLINE=false.
    status: completed
  - id: 0.6.9
    content: Creare deploy/wapp-pro-app/.env.gateway.template — conținut EXACT din doc secțiunea 10.3 linii 2094-2123 cu ${BAO:...} placeholders. Include GATEWAY_PORT=7781, WORKERS_HEALTH_PORT=7784, toate URL-urile LLM/Redis/PG/Zitadel.
    status: completed
  - id: 0.6.10
    content: "Creare deploy/wapp-pro-app/scripts/deploy-secrets.sh — script bash complet: (1) validare BAO_ADDR/BAO_ROLE_ID/BAO_SECRET_ID set, (2) login OpenBao AppRole → obținere token, (3) bao kv get secret/wapp → parsare JSON cu jq, (4) sed substituire ${BAO:...} placeholders din .env.*.template → .env.*, (5) chmod 600 .env.*, (6) verificare zero placeholders rămase. Chmod +x."
    status: completed
  - id: 0.6.11
    content: "Creare deploy/wapp-pro-app/scripts/check-baileys-version.sh — script complet: (1) fetch https://raw.githubusercontent.com/WhiskeySockets/Baileys/master/src/Defaults/baileys-version.json cu curl, (2) parsare version cu jq, (3) citire CONFIG_SESSION_PHONE_VERSION din .env.evolution, (4) comparare, (5) dacă diferă: log warning + opțional alertă webhook. Chmod +x."
    status: completed
  - id: 0.6.12
    content: "Creare deploy/wapp-pro-app/scripts/ufw-setup.sh — script UFW complet conform doc GAP-12 linii 2283-2290: ufw default deny incoming, ufw default allow outgoing, ufw allow from 10.0.1.10 to any port 26000 proto tcp, ufw allow from 10.0.1.10 to any port 26001 proto tcp, ufw allow from 10.0.1.10 to any port 26002 proto tcp, ufw allow from 10.0.1.10 to any port 26004 proto tcp (FĂRĂ 26003 — port nealocat), ufw allow ssh, ufw --force enable. Chmod +x."
    status: completed
  - id: 0.6.13
    content: "Modificare scripts/deploy_agent.sh — adăugare mapping pentru noul LXC: în HOST_SSH (linia ~38) adăugare [lxc-wapp-pro-app]='wapp-pro-app', în HOST_CONFIG (linia ~55) adăugare [lxc-wapp-pro-app]='lxc-wapp-pro-app'. Fără aceasta, comanda deploy_agent.sh lxc-wapp-pro-app din Sprint 1.6 va eșua cu 'Unknown host code'."
    status: completed
  - id: 1.0.1
    content: "Pe hz.215: pct move-disk 105 rootfs local — migrare rootfs de pe HDD pe NVMe. Poate dura minute. Verificare finală: pct config 105 | grep rootfs → trebuie să arate 'local:105/...'."
    status: completed
  - id: 1.0.2
    content: "Pe hz.215: pct set 105 --hostname wapp-pro-app --cores 4 --memory 10240 --swap 2048 --features keyctl=1,nesting=1. Apoi: pct resize 105 rootfs 50G. Verificare: pct config 105 complet — toate valorile corespund cu starea țintă din doc linii 2349-2361."
    status: completed
  - id: 1.0.3
    content: "Pe hz.215: pct set 105 --net0 name=eth0,bridge=vmbr4000,ip=10.0.1.105/24,gw=10.0.1.1,type=veth. Apoi: pct set 105 --startup order=5 (autostart la boot Proxmox). Verificare: grep net0 /etc/pve/lxc/105.conf + grep startup /etc/pve/lxc/105.conf."
    status: completed
  - id: 1.0.4
    content: "Pe hz.215: pct start 105. Verificare: pct status 105 → running. Apoi SSH: ssh root@10.0.1.105 de pe hz.215. FALLBACK: dacă SSH eșuează (sshd inactiv sau lipsă authorized_keys), folosește 'pct enter 105' pe hz.215 pentru: (a) apt install -y openssh-server, (b) mkdir -p /root/.ssh, (c) copiere cheia publică din hz.215 în /root/.ssh/authorized_keys, (d) systemctl enable --now sshd. Apoi retry SSH."
    status: completed
  - id: 1.0.5
    content: "Copiere SSH keys pe LXC: asigură toate cheile publice din cluster (id_ed25519_production.pub) sunt în authorized_keys pe wapp-pro-app. Apoi rulare mesh_keys.py actualizat (cu wapp-pro-app în PROXIED_NODES) de pe stația locală — propagare SSH config pe TOT clusterul."
    status: completed
  - id: 1.0.6
    content: "Verificare SSH mesh: ssh wapp-pro-app de pe orchestrator, de pe hz.247, de pe hz.113 — toate trebuie să funcționeze fără parolă, prin ProxyJump hz.215."
    status: completed
  - id: 1.0.7
    content: "Pe wapp-pro-app: apt update && apt full-upgrade -y. Apoi: timedatectl set-timezone Europe/Bucharest. Verificare: timedatectl → confirmă 'Time zone: Europe/Bucharest' ȘI 'NTP synchronized: yes' (sau 'System clock synchronized: yes'). Dacă NTP nu e sincronizat: apt install -y chrony && systemctl enable --now chrony, apoi re-verificare."
    status: completed
  - id: 1.0.8
    content: "Pe wapp-pro-app: apt install -y curl wget htop jq ca-certificates gnupg postgresql-client redis-tools. Verificare FIECARE: psql --version, redis-cli --version, jq --version, curl --version."
    status: completed
  - id: 1.0.9
    content: "Pe wapp-pro-app: curl -fsSL https://get.docker.com | sh. Apoi: apt-mark hold containerd.io (GAP-02 — previne upgrade accidental). Apoi: apt install -y docker-compose-plugin (dacă nu inclus deja). Verificare: docker --version, docker compose version, apt-mark showhold | grep containerd."
    status: completed
  - id: 1.0.10
    content: "Pe wapp-pro-app: docker run --rm hello-world — verificare Docker funcțional complet în LXC unprivileged cu nesting+keyctl."
    status: completed
  - id: 1.0.11
    content: "Pe wapp-pro-app: creare /etc/docker/daemon.json cu: {\"log-driver\":\"json-file\",\"log-opts\":{\"max-size\":\"20m\",\"max-file\":\"5\"},\"dns\":[\"1.1.1.1\",\"8.8.8.8\"]}. Restart: systemctl restart docker. Verificare: docker info | grep 'Logging Driver' → json-file."
    status: completed
  - id: 1.0.12
    content: "Pe wapp-pro-app: mkdir -p /opt/stacks/evolution-wapp/{config,logs,scripts}. Populare /opt/stacks/evolution-wapp/ DOAR din staging temp (flux 0.6.0): rsync -avz $STAGING/ wapp-pro-app:/opt/stacks/evolution-wapp/ — fără copiere directă din întreg arborele repo internalCMDB pe LXC. chmod +x /opt/stacks/evolution-wapp/scripts/*.sh. Verificare: ls -la /opt/stacks/evolution-wapp/ — doar compose, templates, scripts; zero director .git."
    status: completed
  - id: 1.0.13
    content: "Pe wapp-pro-app: executare ufw-setup.sh (sau manual dacă preferat). Verificare: ufw status verbose → reguli ALLOW pe porturile 26000,26001,26002,26004 doar de la 10.0.1.10, SSH allowed, default deny incoming. Test negativ: de pe alt IP (nu 10.0.1.10) conexiune la port 26000 trebuie refuzată."
    status: completed
  - id: 1.0.14
    content: "Pe wapp-pro-app: validare conectivitate — ping -c3 10.0.1.10 (VIP), ping -c3 10.0.1.107 (postgres), dig redis.infraq.app, dig s3cr3ts.neanelu.ro, dig pa55words.neanelu.ro. TOATE 5 trebuie PASS."
    status: completed
  - id: 1.0.15
    content: "Pe wapp-pro-app: validare servicii remote — redis-cli --tls -h redis.infraq.app -p 443 --sni redis.infraq.app PING (așteptăm NOAUTH sau PONG, NU timeout/connection refused), curl http://10.0.1.10:49001/health (200), curl http://10.0.1.10:49002/health (200)."
    status: completed
  - id: 1.0.16
    content: "Pe wapp-pro-app: instalare Promtail (binary sau docker). Configurare: scrape Docker logs din /var/lib/docker/containers/**/*.log, label host=wapp-pro-app, push la Loki endpoint pe orchestrator. Verificare: docker logs generează output → așteptare 2min → verificare log entries cu label host=wapp-pro-app vizibile în Grafana Explore → Loki."
    status: completed
  - id: 1.0.17
    content: "Pe wapp-pro-app: copiere check-baileys-version.sh în /opt/stacks/evolution-wapp/scripts/ (dacă nu deja copiat în 1.0.12). Adăugare crontab: 0 6 * * 1 /opt/stacks/evolution-wapp/scripts/check-baileys-version.sh >> /var/log/baileys-check.log 2>&1. Test manual: bash /opt/stacks/evolution-wapp/scripts/check-baileys-version.sh — verificare output fără erori."
    status: completed
  - id: 1.1.1
    content: "Pe postgres-main: verificare/ajustare listen_addresses să includă 10.0.1.107 (sau '*'). Dacă lipsește, editare postgresql.conf, restart PostgreSQL. Verificare: pg_isready -h 10.0.1.107 → accepting connections."
    status: completed
  - id: 1.1.2
    content: "Pe postgres-main: adăugare pg_hba.conf — 2 linii noi: 'host evolution_api evo_api 10.0.1.105/32 scram-sha-256' și 'host evolution_wapp evo_wapp 10.0.1.105/32 scram-sha-256'. Reload: psql -U postgres -c 'SELECT pg_reload_conf();'. Verificare: cat pg_hba.conf | grep 10.0.1.105 → 2 linii."
    status: completed
  - id: 1.1.3
    content: "Pe postgres-main: CREATE USER evo_api WITH PASSWORD '<pg-evo-api-password din 0.5>'; CREATE DATABASE evolution_api OWNER evo_api; Verificare: \\l arată evolution_api cu owner evo_api."
    status: completed
  - id: 1.1.4
    content: "Pe postgres-main: CREATE USER evo_wapp WITH PASSWORD '<pg-evo-wapp-password din 0.5>'; CREATE DATABASE evolution_wapp OWNER evo_wapp; \\c evolution_wapp; CREATE SCHEMA wapp AUTHORIZATION evo_wapp; Verificare: \\dn arată schema wapp."
    status: completed
  - id: 1.1.5
    content: "Verificare izolare: din sesiune psql cu user evo_api: \\c evolution_wapp → FATAL: permission denied. Din sesiune cu user evo_wapp: \\c evolution_api → FATAL: permission denied."
    status: completed
  - id: 1.1.6
    content: "De pe wapp-pro-app: psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SET search_path TO wapp; SELECT current_schema();' → 'wapp'. Apoi: psql -h 10.0.1.107 -U evo_api -d evolution_api -c 'SELECT 1;' → 1."
    status: completed
  - id: 1.1.7
    content: "Pe postgres-main: creare script backup /opt/scripts/backup-wapp-dbs.sh (pg_dump -Fc evolution_api + pg_dump -Fc evolution_wapp, compresie custom format, output în /var/backups/wapp/, find /var/backups/wapp/ -mtime +30 -delete pentru retenție 30 zile). Crontab postgres user: 0 3 * * * /opt/scripts/backup-wapp-dbs.sh. chmod +x. Test manual: rulare script → verificare fișier backup creat cu ls -la /var/backups/wapp/."
    status: completed
  - id: 1.2.1
    content: "Pe orchestrator: docker exec redis-shared redis-cli ACL SETUSER wapp on ><redis-wapp-password din 0.5> ~wapp:* ~evo-core:* ~bull:* &wapp:* &evo-core:* &bull:* +@all -acl -config -shutdown. Apoi: docker exec redis-shared redis-cli ACL SAVE. Verificare: ACL LIST | grep wapp → user prezent cu permisiunile corecte."
    status: completed
  - id: 1.2.2
    content: "De pe wapp-pro-app: redis-cli --tls -h redis.infraq.app -p 443 --sni redis.infraq.app --user wapp --pass <pw> -n 8 DBSIZE → 0. Apoi: redis-cli ... -n 9 DBSIZE → 0. Confirmă DB-urile alocate sunt goale."
    status: completed
  - id: 1.2.3
    content: "Pe wapp-pro-app: instalare Node.js 24 LTS (curl -fsSL https://deb.nodesource.com/setup_24.x | bash && apt install -y nodejs). Verificare: node --version → v24.x, npm --version."
    status: completed
  - id: 1.2.4
    content: "Pe wapp-pro-app: creare script /tmp/test-bullmq.mjs care: import { Queue, Worker } din bullmq, creează Queue 'test-wapp' pe Redis DB 9 cu auth user wapp TLS, adaugă job {test:true}, creează Worker care procesează și logghează, verifică completare, apoi cleanup (queue.obliterate). Rulare: node /tmp/test-bullmq.mjs → 'Job completed successfully'."
    status: completed
  - id: 1.2.5
    content: "De pe wapp-pro-app: redis-benchmark --tls -h redis.infraq.app -p 443 --sni redis.infraq.app --user wapp --pass <pw> -n 1000 -q — verificare p99 < 5ms. Documentare latență reală."
    status: completed
  - id: 1.2.6
    content: "De pe wapp-pro-app: curl -X POST http://10.0.1.10:49001/v1/chat/completions -H 'Content-Type: application/json' -d '{\"model\":\"qwq-32b\",\"messages\":[{\"role\":\"user\",\"content\":\"test\"}],\"max_tokens\":10}' — verificare răspuns JSON cu choices[0].message. Similar pe 49002."
    status: completed
  - id: 1.3.1
    content: "SCP deploy/orchestrator/evolution-wapp.yml din repo pe orchestrator la /opt/traefik/dynamic/evolution-wapp.yml. Verificare: ls -la /opt/traefik/dynamic/evolution-wapp.yml → fișier prezent."
    status: completed
  - id: 1.3.2
    content: "Așteptare 30s Traefik hot-reload. Verificare: curl -sI https://infraq.app/wapp/v1/health → HTTP 502 (NU 404 — 502 confirmă ruta recunoscută dar backend inexistent). curl -sI https://infraq.app/wapp/ → HTTP 502."
    status: completed
  - id: 1.4.1
    content: "Pe hz.247: CITEȘTE mai întâi structura config HAProxy existentă (documentată în audit 0.2.9). Append conținut deploy/haproxy/wapp-pro-app.cfg la config HAProxy. Validare sintaxă ÎNAINTE de reload: haproxy -c -f /path/to/haproxy.cfg → zero erori."
    status: completed
  - id: 1.4.2
    content: "Pe hz.247: systemctl reload haproxy — zero erori (verificare: systemctl status haproxy → active). Verificare de pe wapp-pro-app: curl -so /dev/null -w '%{http_code}' http://10.0.1.10:26010/ → 000 (conn refused, serviciu nu rulează încă) sau 502. Ambele sunt PASS."
    status: completed
  - id: 1.5.1
    content: "Înregistrare client OIDC 'wapp-gateway' în Zitadel la pa55words.neanelu.ro — tip WEB, redirect URIs: https://infraq.app/wapp/auth/callback, https://infraq.app/wapp/api/auth/callback. Documentare Client ID generat."
    status: completed
  - id: 1.5.2
    content: "De pe wapp-pro-app: curl -s https://pa55words.neanelu.ro/.well-known/jwks.json | jq '.keys | length' → >0 (cel puțin o cheie). Confirmă JWKS accesibil din VLAN."
    status: completed
  - id: 1.5.3
    content: "Pe orchestrator: verificare KV v2 mount activ: bao secrets list → 'secret/' prezent. Dacă nu: bao secrets enable -path=secret kv-v2. Apoi: creare policy wapp: bao policy write wapp - <<'EOF' path \"secret/data/wapp/*\" { capabilities = [\"read\"] } EOF. Verificare: bao policy read wapp."
    status: completed
  - id: 1.5.4
    content: "Pe orchestrator: bao kv put secret/wapp evolution-api-key=<val din 0.5> webhook-internal-secret=<val din 0.5> pg-evo-api-password=<val din 0.5> pg-evo-wapp-password=<val din 0.5> redis-wapp-password=<val din 0.5> zitadel-client-id=<val din 1.5.1>. Verificare: bao kv get secret/wapp → 6 chei prezente."
    status: completed
  - id: 1.5.5
    content: "Pe orchestrator: enable approle auth dacă nu activ: bao auth enable approle (ignoră eroare dacă deja activ). Creare role: bao write auth/approle/role/wapp token_policies=wapp token_ttl=720h. Generare: bao read auth/approle/role/wapp/role-id → notare. bao write -f auth/approle/role/wapp/secret-id → notare. Documentare Role ID și Secret ID."
    status: completed
  - id: 1.5.6
    content: "Pe wapp-pro-app: wget https://github.com/openbao/openbao/releases/download/v2.5.0/bao_2.5.0_linux_amd64.deb && dpkg -i bao_2.5.0_linux_amd64.deb && rm bao_2.5.0_linux_amd64.deb. Verificare: bao version → OpenBao v2.5.0."
    status: completed
  - id: 1.5.7
    content: "Pe wapp-pro-app: dacă lipsesc template-urile, re-rsync din staging temp (0.6.0) — nu din checkout repo pe LXC. export BAO_ADDR=https://s3cr3ts.neanelu.ro, BAO_ROLE_ID, BAO_SECRET_ID (din 1.5.5). bash /opt/stacks/evolution-wapp/scripts/deploy-secrets.sh → .env.evolution + .env.gateway."
    status: completed
  - id: 1.5.8
    content: "Verificare .env-uri complete: grep -c 'BAO:' /opt/stacks/evolution-wapp/.env.* → 0 (zero placeholders nerezolvate). stat -c '%a' /opt/stacks/evolution-wapp/.env.evolution → 600. stat -c '%a' /opt/stacks/evolution-wapp/.env.gateway → 600. wc -l .env.evolution → ~60 linii. wc -l .env.gateway → ~30 linii. Spot check: grep EVOLUTION_API_KEY .env.evolution → valoare hex 64 chars, nu placeholder."
    status: completed
  - id: 1.6.1
    content: "Adăugare wapp-pro-app ca host în internalCMDB seed (host_code: lxc-wapp-pro-app, host_type: lxc_guest, parent: hz.215, IP: 10.0.1.105). Pattern existent din shared_service_seed.py."
    status: completed
  - id: 1.6.2
    content: "Adăugare 4 servicii WAPP în shared_service_seed.py: evo-wapp-core (Evolution API v2.3.7, port 26000/7780), evo-wapp-gateway (Fastify 5.8.4, port 26001/7781), evo-wapp-workers (BullMQ, port 26004/7784), wapp-admin (Next.js 16.2.1, port 26002/7782). host_hint: '10.0.1.105 (lxc-wapp-pro-app)'."
    status: completed
  - id: 1.6.3
    content: Adăugare metadata proxy nodes (11 noduri Tier 1+2, 11 /24-uri unice, haproxy_port 26100-26110, tier/subnet24) în seed — doar metadata pentru vizualizare dashboard, nu deploy real microsocks (Etapa 2).
    status: completed
  - id: 1.6.4
    content: "Deploy agent internalCMDB pe wapp-pro-app: ./scripts/deploy_agent.sh lxc-wapp-pro-app. Pre-condiții: deploy_agent.sh conține mapping lxc-wapp-pro-app (todo 0.6.13), config lxc-wapp-pro-app.toml există (todo 0.6.5), SSH alias wapp-pro-app funcționează (todo 1.0.5-1.0.6). Verificare: ssh wapp-pro-app systemctl status internalcmdb-agent → active, journalctl arată heartbeat trimis."
    status: completed
  - id: 1.6.5
    content: "SCP deploy/observability/prometheus/prometheus.yml actualizat pe orchestrator la /opt/prometheus/ (sau path-ul real al config-ului). Restart container Prometheus: docker restart prometheus. Verificare: Prometheus targets page (http://localhost:9090/targets sau via Grafana) arată 3 noi targets evo-wapp-* (vor fi DOWN — expected, serviciile nu rulează încă) + 10.0.1.105 în ICMP probes."
    status: completed
  - id: smoke.1
    content: "Smoke 1: ssh wapp-pro-app uptime → uptime afișat"
    status: completed
  - id: smoke.2
    content: "Smoke 2: ssh wapp-pro-app hostname → 'wapp-pro-app'"
    status: completed
  - id: smoke.3
    content: "Smoke 3: ssh wapp-pro-app df -h / → ~50G pe NVMe (local storage)"
    status: completed
  - id: smoke.4
    content: "Smoke 4: pct config 105 pe hz.215 → features: keyctl=1,nesting=1, unprivileged: 1"
    status: completed
  - id: smoke.5
    content: "Smoke 5: ssh wapp-pro-app docker ps → lista goală, zero erori"
    status: completed
  - id: smoke.6
    content: "Smoke 6: ssh wapp-pro-app docker compose version → versiune afișată"
    status: completed
  - id: smoke.7
    content: "Smoke 7: ssh wapp-pro-app ufw status → reguli active: ALLOW 26000,26001,26002,26004 de la 10.0.1.10"
    status: completed
  - id: smoke.8
    content: "Smoke 8: ssh wapp-pro-app timedatectl → Europe/Bucharest ȘI NTP synchronized"
    status: completed
  - id: smoke.9
    content: "Smoke 9: psql -h 10.0.1.107 -U evo_api -d evolution_api -c 'SELECT 1' de pe wapp-pro-app → 1"
    status: completed
  - id: smoke.10
    content: "Smoke 10: psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SET search_path TO wapp; SELECT 1' → 1"
    status: completed
  - id: smoke.11
    content: "Smoke 11: docker exec redis-shared redis-cli ACL LIST pe orchestrator → user wapp prezent cu permisiuni corecte"
    status: completed
  - id: smoke.12
    content: "Smoke 12: curl -sI https://infraq.app/wapp/v1/health → HTTP 502 (rută activă, backend absent)"
    status: completed
  - id: smoke.13
    content: "Smoke 13: curl -so /dev/null -w '%{http_code}' http://10.0.1.10:26010/ de pe wapp-pro-app → 000 sau 502"
    status: completed
  - id: smoke.14
    content: "Smoke 14: bao kv get secret/wapp pe orchestrator → 6 chei prezente (evolution-api-key, webhook-internal-secret, pg-evo-api-password, pg-evo-wapp-password, redis-wapp-password, zitadel-client-id)"
    status: completed
  - id: smoke.15
    content: "Smoke 15: grep -c 'BAO:' /opt/stacks/evolution-wapp/.env.* pe wapp-pro-app → 0 (zero placeholders)"
    status: completed
  - id: smoke.16
    content: "Smoke 16: ssh wapp-pro-app echo OK de pe orchestrator, hz.247, hz.113 → OK pe toate (mesh SSH complet)"
    status: completed
  - id: smoke.17
    content: "Smoke 17: ssh wapp-pro-app node --version → v24.x (Node.js LTS instalat, necesar Etapa 3)"
    status: completed
  - id: smoke.18
    content: "Smoke 18: Grafana Explore → Loki → query {host=\"wapp-pro-app\"} → log entries prezente (Promtail funcțional)"
    status: completed
  - id: smoke.19
    content: "Smoke 19: ssh wapp-pro-app systemctl status internalcmdb-agent → active (agent CMDB trimite heartbeat)"
    status: completed
  - id: smoke.20
    content: "Smoke 20: ssh wapp-pro-app 'test ! -d /opt/stacks/evolution-wapp/.git' → exit 0 (bundle deploy fără checkout git internalCMDB pe LXC)"
    status: completed
isProject: false
---

# WAPP Pro App — Plan Implementare Etapa 0 + Etapa 1

## DIRECTIVE ANTI-HALUCINARE — OBLIGATORII LA FIECARE TASK

Aceste reguli sunt **non-negociabile** și se aplică la fiecare task din acest plan:

### 1. AUDIT FIRST — Nu modifica nimic fără a citi starea reală

- ÎNAINTE de a edita orice fișier: CITEȘTE-L COMPLET cu Read tool.
- ÎNAINTE de a rula orice comandă pe o mașină: verifică pe ce mașină ești (hostname, IP) și că ai acces.
- ÎNAINTE de a crea orice fișier nou: verifică cu ls/Glob că directorul părinte există și că fișierul nu există deja.
- ÎNAINTE de a modifica o configurație de serviciu: citește configurația curentă, înțelege structura, identifică exact unde trebuie inserat conținutul nou.

### 2. ZERO PRESUPUNERI — Verifică totul, nu presupune nimic

- NU presupune că un serviciu rulează — verifică cu docker ps, systemctl status, curl health.
- NU presupune că un port este liber — verifică cu ss -tlnp.
- NU presupune că un IP este nefolosit — verifică cu ping.
- NU presupune că un fișier are un anumit conținut — citește-l.
- NU presupune că un path există — verifică cu ls.
- NU presupune că DNS rezolvă — verifică cu dig/nslookup.
- NU presupune versiuni de software — verifică cu --version.

### 3. ZERO INVENȚII — Folosește doar date reale din document sau din audit

- NU inventa IP-uri, porturi, parole, path-uri, nume de servicii sau comenzi.
- TOATE valorile provin din:
  - (a) documentul [docs/wapp_pro_app.md](docs/wapp_pro_app.md) — secțiunile specifice referite în fiecare task, SAU
  - (b) output-ul real al comenzilor de audit executate pe infrastructură.
- Dacă ceva din document contrazice realitatea din audit: OPREȘTE-TE, raportează delta, și cere decizie.

### 4. IMPLEMENTARE COMPLETĂ — Nu minimalist, nu parțial

- Fiecare fișier creat conține TOATE liniile necesare, nu doar un schelet.
- Fiecare configurație include TOATE opțiunile relevante din document (healthchecks, timeouts, logging, limits, etc.).
- NU omite secțiuni „pentru simplitate". NU lasă TODO-uri sau placeholders nerezolvate.
- NU scurta comenzi sau script-uri. Fiecare script este complet funcțional, cu error handling, validare argumente, și mesaje descriptive.

### 5. VERIFICARE DUPĂ FIECARE MODIFICARE

- După fiecare comandă care modifică starea: verifică rezultatul cu o comandă de citire.
- După fiecare fișier creat/editat: citește fișierul înapoi și confirmă conținutul.
- După fiecare operație de rețea: testează conectivitatea.
- După fiecare restart de serviciu: verifică statusul și logurile.

### 6. RAȚIONARE COGNITIVĂ — Gândește înainte de a acționa

- La fiecare task, răspunde mental la: CE fac? DE CE fac asta? CE depinde de asta? CE se întâmplă dacă eșuează?
- Identifică dependențele: acest task depinde de completarea cu succes a task-urilor anterioare.
- Identifică riscurile: dacă acest task eșuează, ce rămâne într-o stare inconsistentă?
- Identifică rollback-ul: dacă trebuie să anulez, ce pași sunt necesari?

### 7. CONTEXT DIN DOCUMENT — Referință obligatorie

- Fiecare task referă o secțiune specifică din docs/wapp_pro_app.md.
- CITEȘTE secțiunea din document ÎNAINTE de a implementa task-ul.
- Dacă secțiunea din document a fost modificată de la ultima citire: RECITEȘTE-O.
- Secțiuni cheie de referință: 1 (Sumar), 1A (Stack Tehnologic), 2 (Topologie), 3 (Porturi), 4 (DB Schema), 10 (Deployment), GAP-01 prin GAP-16, Secțiunea C (Sprint-uri).

### 8. REPO internalCMDB ≠ WAPP PRO — STAGING TEMP + CE RĂMÂNE PE LXC

- **Acest repository (internalCMDB)** este platforma CMDB + inventar + agenți + deploy fragmente pentru întreaga infrastructură. **Nu** este monorepo-ul aplicației WAPP Pro (Gateway Fastify, Workers, Next.js admin). Codul aplicației WAPP Pro va trăi într-un repo dedicat (Etapa 3); aici există doar **artefacte operaționale** versionate: `deploy/wapp-pro-app/`*, Traefik/HAProxy/Prometheus, `mesh_keys.py`, `lxc-wapp-pro-app.toml`, `shared_service_seed.py`, `deploy_agent.sh`.
- **Bundle-ul destinat LXC-ului wapp-pro-app** (compose, `.env.*.template`, scripturi shell) se **asamblează întâi într-un director temporar** pe mașina de deploy (ex. `mktemp -d /tmp/wapp-pro-staging-XXXXXX`), se verifică conținutul, apoi se transferă pe LXC prin `rsync`/`scp` **doar acel director** către `/opt/stacks/evolution-wapp/`. **Interdicție**: `git clone` al repo internalCMDB pe LXC sau copierea întregului arbore de lucru.
- **Pe discul LXC wapp-pro-app**, în afară de imagini Docker (pull din registry) și date volume, serviciile **native instalate ca daemon** (systemd) se limitează la: **internalcmdb-agent** (colector CMDB), **Promtail** (sau echivalent log shipping), plus stack-ul standard (ssh, docker, ufw, chrony). **Nu** se menține pe LXC cod sursă complet pentru gateway/workers/admin — doar fișierele minime din staging și, după Etapa 3, containere din imagini GHCR.

---

## ETAPA 0 — PRE-FLIGHT: AUDIT + CREDENȚIALE + REPO

### Sprint 0.1 — Audit hz.215 + LXC 105 (readonly, zero modificări)

Ref doc: Secțiunea C Sprint 1.0 (linia 2373), GAP-01 (linia 2202), GAP-03 (linia 2221).

Verificări SSH pe hz.215, ZERO modificări:

- `pct status 105` — confirmă oprit, container normal (nu template)
- `pct config 105` — documentează complet: features, storage, cores, RAM, network, unprivileged
- `pvesm status` — verifică storage `local` (NVMe) cu >50GB liber
- `ip addr show vmbr4000` — confirmă bridge VLAN 4000 activ
- `ping -c1 10.0.1.105` — TREBUIE să eșueze (IP neocupat)

**Criteriu completare**: Raport audit PASS/FAIL cu delta față de premisele din document.

### Sprint 0.2 — Audit servicii shared (readonly, zero modificări)

Ref doc: Secțiunea 1A.5 (linia 1191), 2.2 Conectivitate (linia 1341).

Verificări pe orchestrator, postgres-main, HAProxy (hz.247):

- Redis: PING, ACL LIST (user wapp?), DBSIZE pe DB 8 și 9
- OpenBao: /v1/sys/health (initialized, unsealed, versiune)
- Zitadel: openid-configuration, JWKS
- PostgreSQL: `\l` (DB-uri existente?), `SHOW listen_addresses`, `pg_hba.conf`, `df -h`
- LLM: health pe 49001, 49002
- HAProxy hz.247: locație config (monolithic vs includes), structura, porturile 26000-26013 libere

**Criteriu completare**: Raport audit PASS/FAIL cu probleme și acțiuni necesare.

### Sprint 0.3 — Audit rețea + DNS + porturi (readonly, zero modificări)

Ref doc: Secțiunea 2.2 Conectivitate (linia 1341), 2.3 Rutare (linia 1355).

- DNS resolution din VLAN 4000: redis.infraq.app, s3cr3ts.neanelu.ro, pa55words.neanelu.ro
- Traefik pe orchestrator: absența rutelor /wapp/ în /opt/traefik/dynamic/
- HAProxy hz.247: porturile 26000-26013 nu sunt bind-uite (ss -tlnp)

### Sprint 0.4 — Backup LXC 105

Ref doc: Sprint 1.0 (linia 2375) — LXC 105 există ca "Cerniq-prod".

- `vzdump 105 --storage hdd-archive --compress zstd --mode stop` — backup complet, safety net

### Sprint 0.5 — Generare credențiale

Ref doc: Sprint 1.5 task-uri 1.5.1-1.5.2 (linia 2449), Sprint 1.1 (linia 2401).

- 5 secrete cu `openssl rand -hex 32`
- Salvare temporară securizată pe orchestrator (`/root/.wapp-credentials.env`, chmod 600)
- Consumate de Sprint-urile 1.1 (DB passwords), 1.2 (Redis password), 1.5 (OpenBao storage)

### Sprint 0.6 — Pregătire artefacte repo + flux staging (14 operații)

Ref doc: Secțiunile 10.1-10.5 (linii 1916-2190), secțiunea 3 (linii 1370-1422), GAP-12 (linii 2283-2290). **Directiva 8** (staging temp → LXC; repo internalCMDB ≠ repo WAPP Pro).

**Separare clară**:


| Unde                                                    | Ce se versionează / creează                                                                                                                                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Repo internalCMDB**                                   | Fragmente infra: Traefik, HAProxy, Prometheus, `mesh_keys.py`, `deploy/configs/agents/*.toml`, `deploy_agent.sh`, `shared_service_seed.py`, **și** catalogul `deploy/wapp-pro-app/` (sursa de adevăr pentru bundle-ul trimis pe LXC) |
| **Director temp** (`mktemp -d /tmp/wapp-pro-staging-`*) | Copie verificată a conținutului care merge pe LXC — **înainte** de `rsync` către `wapp-pro-app:/opt/stacks/evolution-wapp/` (todo 0.6.0)                                                                                             |
| **LXC wapp-pro-app**                                    | Doar `/opt/stacks/evolution-wapp/` fără `.git`, volume Docker, **daemon-e systemd**: `internalcmdb-agent`, Promtail, Docker — **nu** întreg repo internalCMDB                                                                        |


**Fișiere noi** (9):


| Fișier                                                 | Ref doc                            |
| ------------------------------------------------------ | ---------------------------------- |
| `deploy/orchestrator/evolution-wapp.yml`               | Secțiunea 10.4 linii 2127-2173     |
| `deploy/haproxy/wapp-pro-app.cfg`                      | Secțiunea 3.2 linii 1383-1390      |
| `deploy/configs/agents/lxc-wapp-pro-app.toml`          | Pattern din lxc-postgres-main.toml |
| `deploy/wapp-pro-app/docker-compose.yml`               | Secțiunea 10.1 linii 1920-2022     |
| `deploy/wapp-pro-app/.env.evolution.template`          | Secțiunea 10.2 linii 2029-2087     |
| `deploy/wapp-pro-app/.env.gateway.template`            | Secțiunea 10.3 linii 2094-2123     |
| `deploy/wapp-pro-app/scripts/deploy-secrets.sh`        | Secțiunea 1A.6                     |
| `deploy/wapp-pro-app/scripts/check-baileys-version.sh` | GAP-04 linia 2227                  |
| `deploy/wapp-pro-app/scripts/ufw-setup.sh`             | GAP-12 linii 2283-2290             |


**Fișiere modificate** (4):


| Fișier                                           | Modificare                                                                       |
| ------------------------------------------------ | -------------------------------------------------------------------------------- |
| `subprojects/cluster-key-mesh/mesh_keys.py`      | Adăugare `('wapp-pro-app', '10.0.1.105', 'hz.215')` în PROXIED_NODES (linia 130) |
| `deploy/configs/agents/hz-215.toml`              | Schimbare '105 (Cerniq-prod)' → '105 (wapp-pro-app)' (linia 5)                   |
| `deploy/observability/prometheus/prometheus.yml` | Adăugare 3 scrape jobs + 10.0.1.105 la blackbox-icmp targets                     |
| `scripts/deploy_agent.sh`                        | Adăugare `[lxc-wapp-pro-app]` în HOST_SSH (linia ~38) și HOST_CONFIG (linia ~55) |


**Directoare noi necesare**: `deploy/haproxy/`, `deploy/wapp-pro-app/`, `deploy/wapp-pro-app/scripts/`

**Transfer pe LXC**: obligatoriu prin staging (todo **0.6.0** + **1.0.12**); interzisă copierea întregului arbore internalCMDB pe wapp-pro-app.

---

## ETAPA 1 — FUNDAȚIE INFRASTRUCTURĂ

### Sprint 1.0 — Reprofilare LXC 105 (17 task-uri)

Ref doc: Secțiunea C Sprint 1.0 task-uri 1.0.1-1.0.19 (linii 2373-2399), stare țintă LXC (linii 2349-2361).

**Bloc A — Migrare și reprofilare** (task-uri 1.0.1-1.0.3):

- Migrare rootfs pe NVMe, set hostname/cores/RAM/features/resize/network/autostart
- Verificare: `pct config 105` corespunde exact cu starea țintă din doc

**Bloc B — Pornire și SSH** (task-uri 1.0.4-1.0.6):

- Start LXC, SSH direct, fallback via `pct enter` dacă SSH eșuează
- Deploy mesh_keys.py actualizat, propagare SSH config, verificare mesh complet

**Bloc C — Bootstrap OS** (task-uri 1.0.7-1.0.8):

- apt update/upgrade, timezone Europe/Bucharest, verificare NTP sincronizat
- Instalare tools: curl, wget, htop, jq, ca-certificates, gnupg, postgresql-client, redis-tools

**Bloc D — Docker** (task-uri 1.0.9-1.0.12):

- Docker CE via get.docker.com, pin containerd.io (GAP-02), docker-compose-plugin
- Verificare hello-world, daemon.json (log rotation + DNS), creare directoare, **rsync staging → LXC** (directiva 8), fără clone repo

**Bloc E — Security și validare** (task-uri 1.0.13-1.0.17):

- UFW cu porturi specifice 26000,26001,26002,26004 (nu range — 26003 nealocat)
- Validare conectivitate (ping VIP, postgres, dig DNS x3), validare servicii remote
- Promtail → Loki, cron Baileys version check

### Sprint 1.1 — Baze de date (7 task-uri)

Ref doc: Secțiunea C Sprint 1.1 (linii 2401-2414), Secțiunea 4 (linia 1425).

Ordinea critică: `listen_addresses` + `pg_hba.conf` ÎNAINTE de `CREATE USER/DATABASE`. Parole din Sprint 0.5.

### Sprint 1.2 — Redis (6 task-uri)

Ref doc: Secțiunea C Sprint 1.2 (linii 2416-2426), Secțiunea 6 BullMQ (linia 1722).

ACL user pe orchestrator, verificare DB 8/9 libere, instalare Node.js 24 LTS, test BullMQ funcțional, benchmark latență TLS, test LLM endpoints.

### Sprint 1.3 — Traefik (2 task-uri)

Ref doc: Secțiunea 10.4 (linii 2125-2173), Sprint 1.3 (linii 2428-2435).

SCP + verificare hot-reload. Rezultat așteptat: HTTP 502 (rute recunoscute, backend inexistent).

### Sprint 1.4 — HAProxy (2 task-uri)

Ref doc: Secțiunea 3.2 (linii 1383-1390), Sprint 1.4 (linii 2437-2443).

Citire structură HAProxy existentă (din audit 0.2.9), append config, validare sintaxă, reload, verificare porturi.

### Sprint 1.5 — Credentials + OpenBao (8 task-uri)

Ref doc: Sprint 1.5 (linii 2445-2459), Secțiunile 10.2-10.3, 1A.6 OpenBao (linia 1202).

Secvența: Zitadel OIDC client → OpenBao policy + KV mount + secrets + AppRole → bao CLI pe LXC → deploy-secrets.sh → .env generate → verificare zero placeholders.

**Notă critică**: Task 1.5.1 (Zitadel OIDC client) poate necesita intervenție manuală prin UI Zitadel la `https://pa55words.neanelu.ro`. Se verifică mai întâi dacă se poate face programatic cu Zitadel admin API.

### Sprint 1.6 — internalCMDB + observability (5 task-uri)

Ref doc: Sprint 1.6 (linii 2461-2468), Secțiunea 10.5 Prometheus (linii 2175-2190).

Pre-condiții pentru deploy agent (1.6.4): deploy_agent.sh conține mapping lxc-wapp-pro-app (0.6.13), config TOML există (0.6.5), SSH alias funcționează (1.0.5-1.0.6).

---

## DIAGRAMA DEPENDENȚE

```mermaid
flowchart TD
    A01["0.1 Audit hz.215"] --> A04["0.4 Backup LXC"]
    A02["0.2 Audit shared"] --> A05["0.5 Gen credentials"]
    A03["0.3 Audit rețea"] --> A05
    A04 --> A06["0.6 Pregătire repo + staging 14 tasks"]
    A05 --> A06
    A06 --> S10["1.0 Reprofilare LXC 17 tasks"]
    S10 --> S11["1.1 Baze de date"]
    S10 --> S12["1.2 Redis + Node.js"]
    S10 --> S13["1.3 Traefik"]
    S10 --> S14["1.4 HAProxy"]
    S11 --> S15["1.5 Credentials + OpenBao"]
    S12 --> S15
    S13 --> S15
    S14 --> S15
    S15 --> S16["1.6 internalCMDB + Prometheus"]
    S16 --> ST["Smoke Test 20/20"]
```



Sprint-urile 1.1, 1.2, 1.3, 1.4 rulează **în paralel**. Sprint 1.5 depinde de toate 4. Sprint 1.6 este ultimul. Smoke test final 20/20 PASS = Etapa 1 completă.

---

## CE NU ESTE INCLUS ÎN ETAPA 0+1

Următoarele sunt explicit în afara scope-ului:

- **Repo aplicație WAPP Pro** (Gateway, Workers, Admin Next.js): nu se dezvoltă în internalCMDB; codul sursă va trăi într-un repository dedicat (build imagini GHCR, CI/CD separat). internalCMDB păstrează doar artefactele de deploy listate la directiva 8.
- **Etapa 2**: Deploy proxy mesh (microsocks pe 11 noduri, HAProxy SOCKS5 26100-26110) — Sprint 2.1-2.5
- **Etapa 3**: Cod aplicație (Evolution API deploy, scaffolding WAPP Gateway Fastify, webhook, lifecycle) — Sprint 3.1-3.6
- **Etapa 4**: Inbox + UI (frontend Next.js 16.2.1, Socket.IO, componente SaaSPro Ultra) — Sprint 4.1-4.9
- **Etape 5-7**: Anti-ban engine, warm-up LLM, scalare la 22 numere

---

## VERIFICARE COMPLETITUDINE ETAPA 0+1 — SMOKE TEST 20/20


| #   | Verificare                 | Comandă                                                                                   | Rezultat așteptat                                  |
| --- | -------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------- |
| 1   | LXC 105 running            | `ssh wapp-pro-app uptime`                                                                 | Uptime afișat                                      |
| 2   | Hostname corect            | `ssh wapp-pro-app hostname`                                                               | `wapp-pro-app`                                     |
| 3   | NVMe storage 50G           | `ssh wapp-pro-app df -h /`                                                                | ~50G pe local (NVMe)                               |
| 4   | Features LXC               | `pct config 105` pe hz.215                                                                | `features: keyctl=1,nesting=1` + `unprivileged: 1` |
| 5   | Docker funcțional          | `ssh wapp-pro-app docker ps`                                                              | Lista goală, zero erori                            |
| 6   | Docker Compose             | `ssh wapp-pro-app docker compose version`                                                 | Versiune afișată                                   |
| 7   | UFW activ                  | `ssh wapp-pro-app ufw status`                                                             | ALLOW 26000,26001,26002,26004 de la 10.0.1.10      |
| 8   | Timezone + NTP             | `ssh wapp-pro-app timedatectl`                                                            | Europe/Bucharest + NTP synchronized                |
| 9   | DB evolution_api           | `psql -h 10.0.1.107 -U evo_api -d evolution_api -c 'SELECT 1'`                            | Succes                                             |
| 10  | DB evolution_wapp + schema | `psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SET search_path TO wapp; SELECT 1'` | Succes                                             |
| 11  | Redis ACL user wapp        | `docker exec redis-shared redis-cli ACL LIST` pe orchestrator                             | User wapp prezent                                  |
| 12  | Traefik route              | `curl -sI https://infraq.app/wapp/v1/health`                                              | HTTP 502                                           |
| 13  | HAProxy 26010              | `curl -so /dev/null -w '%{http_code}' http://10.0.1.10:26010/`                            | 000 sau 502                                        |
| 14  | OpenBao secrete            | `bao kv get secret/wapp` pe orchestrator                                                  | 6 chei                                             |
| 15  | .env rezolvate             | `grep -c 'BAO:' /opt/stacks/evolution-wapp/.env.`*                                        | 0                                                  |
| 16  | SSH mesh                   | `ssh wapp-pro-app echo OK` de pe orchestrator, hz.247, hz.113                             | OK x3                                              |
| 17  | Node.js LTS                | `ssh wapp-pro-app node --version`                                                         | v24.x                                              |
| 18  | Promtail → Loki            | Grafana Loki query `{host="wapp-pro-app"}`                                                | Log entries prezente                               |
| 19  | CMDB agent                 | `ssh wapp-pro-app systemctl status internalcmdb-agent`                                    | active                                             |
| 20  | Fără repo git în bundle    | `ssh wapp-pro-app test ! -d /opt/stacks/evolution-wapp/.git`                              | exit 0 (directiva 8)                               |


