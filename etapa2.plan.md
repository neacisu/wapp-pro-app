---
name: WappPro Etapa 2
overview: "Plan Etapa 2 WAPP Pro — PROXY MESH. Deploy microsocks pe 11 noduri cluster (10 Tier 1 host IPs + 1 Tier 2 hz.118-spare), rutare prin HAProxy VIP (10.0.1.10:26100–26110), 11 /24-uri unice, max 2 numere/IP. Include: audit vSwitch, compilare+deploy microsocks cu version pin, systemd hardening, UFW per nod, HAProxy mode tcp cu timeout 86400s + timeout connect 5s + TCP health checks, seed DB proxy_nodes (cu CREATE TABLE manual dacă Drizzle migration nu a rulat), repo artifacts, validare completă exit IP + latency. Pre-condiții: Etapa 0+1 completă. 8 sprint-uri, 50 task-uri + 18 smoke."
todos:
  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.0 — PRE-CONDIȚII ȘI BACKUP
  # Verificare stare inițială + backup config critice
  # ═══════════════════════════════════════════════════════════════
  - id: 2.0.1
    content: "AUDIT PRE-CONDIȚII ETAPA 0+1: verificare rapidă — (1) ssh wapp-pro-app hostname → wapp-pro-app, (2) ssh wapp-pro-app docker ps → zero erori, (3) ssh hz.247 systemctl is-active haproxy → active, (4) psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SELECT 1' de pe wapp-pro-app → 1. Dacă ORICARE eșuează: BLOCKER — rezolvă înainte de a continua."
    status: completed
  - id: 2.0.2
    content: "Pe hz.247: backup HAProxy config ÎNAINTE de orice modificare — cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak-etapa2-$(date +%Y%m%d). Verificare: ls -la /etc/haproxy/haproxy.cfg.bak-etapa2-* → fișier backup prezent. NOTĂ: path-ul real poate fi alt director (documentat în audit 0.2.9 din Etapa 0+1) — CITEȘTE config real."
    status: completed
  - id: 2.0.3
    content: "Verificare port 1080 NEOCUPAT pe FIECARE nod cluster: for node in hz.62 hz.113 hz.118 hz.123 hz.157 hz.164 hz.215 hz.223 hz.247 orchestrator; do echo -n \"$node:1080 → \"; ssh $node ss -tlnp sport = :1080 2>/dev/null | grep -c LISTEN; done — TOATE trebuie să returneze 0. Dacă vreunul returnează >0: BLOCKER, identifică procesul."
    status: completed
  - id: 2.0.4
    content: "Verificare port 1081 NEOCUPAT pe hz.118: ssh hz.118 ss -tlnp sport = :1081 → zero LISTEN. Dacă ocupat: BLOCKER."
    status: completed
  - id: 2.0.5
    content: "Verificare hz.157 este PORNIT (host Proxmox, nu LXC-urile stopped): ssh hz.157 uptime → uptime afișat. Dacă SSH eșuează: BLOCKER — hz.157 este Tier 1 proxy node (port 26104), trebuie să fie online."
    status: completed
  - id: 2.0.6
    content: "Verificare stare LXC-uri active pe hz.118 ÎNAINTE de modificări networking: ssh hz.118 'for ct in 100 101 102 103; do echo -n \"LXC $ct: \"; pct status $ct 2>/dev/null || echo N/A; done' — documentează care sunt running. Aceste LXC-uri (server.traktors.ro, tecdocnode, tecdocmysql, mediserver2) NU trebuie afectate de policy routing din Sprint 2.3a."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.1 — AUDIT vSWITCH CONNECTIVITY (toate nodurile cluster)
  # ═══════════════════════════════════════════════════════════════
  - id: 2.1.1
    content: "Verificare vSwitch VLAN 4000 pe FIECARE nod. Comanda per nod: ssh <nod> ip addr show | grep -E '10\\.0\\.1\\.' — documentează output exact. Noduri: hz.62 (așteptat 10.0.1.62), hz.113 (10.0.1.13), hz.118 (10.0.1.4), hz.123 (10.0.1.5), hz.157 (10.0.1.3), hz.164 (10.0.1.6), hz.215 (10.0.1.9 — confirmat activ din Etapa 0+1), hz.223 (10.0.1.8), hz.247 (10.0.1.7 — confirmat activ, hostează HAProxy VIP), orchestrator (10.0.1.18 — confirmat activ din Etapa 0+1)."
    status: completed
  - id: 2.1.2
    content: "Identificare noduri FĂRĂ vSwitch configurat din output-ul 2.1.1. Creare listă explicită: nod, IP așteptat, status (PREZENT/ABSENT)."
    status: completed
  - id: 2.1.3
    content: "Pentru fiecare nod FĂRĂ vSwitch: configurare VLAN 4000. Proxmox (hz.118, hz.157, hz.215, hz.223, hz.247): adăugare în /etc/network/interfaces: auto enp*s*.4000 + iface enp*s*.4000 inet static address 10.0.1.x/24 (fără gateway, fără dns-nameservers). Apoi: ifup enp*s*.4000. Docker/Cloud (hz.62, hz.113, hz.123, hz.164, orchestrator): Netplan yaml /etc/netplan/60-vlan4000.yaml cu vlans: vlan4000: id: 4000 link: <interfață fizică> addresses: [10.0.1.x/24]. Apoi: netplan apply. IMPORTANT: nicio rută default pe VLAN, niciun DNS — doar IP static. Verificare: ip addr show arată IP 10.0.1.x pe interfața VLAN."
    status: completed
  - id: 2.1.4
    content: "Validare conectivitate completă de pe wapp-pro-app: for ip in 10.0.1.62 10.0.1.13 10.0.1.4 10.0.1.5 10.0.1.3 10.0.1.6 10.0.1.9 10.0.1.8 10.0.1.7 10.0.1.18; do echo -n \"$ip: \"; ping -c1 -W2 $ip && echo PASS || echo FAIL; done — TOATE 10 trebuie PASS. Dacă vreunul eșuează: BLOCKER."
    status: completed
  - id: 2.1.5
    content: "Raport audit 2.1: tabel per nod cu: alias, IP vSwitch, interfață, status pre-sprint (PREZENT/NOU), ping de pe wapp-pro-app (PASS/FAIL). Toate 10 PASS → continuă. Orice FAIL → fix înainte de Sprint 2.2."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.2 — DEPLOY MICROSOCKS PE NODURI DOCKER (Tier 1)
  # Noduri: hz.62, hz.113, hz.123, hz.164, orchestrator
  # microsocks pinned la commit specific pentru reproducibilitate
  # ═══════════════════════════════════════════════════════════════
  - id: 2.2.1
    content: "SSH pe hz.62: apt install -y build-essential git (dacă lipsesc). Compilare microsocks cu version pin: git clone https://github.com/rofl0r/microsocks /tmp/microsocks && cd /tmp/microsocks && git log --oneline -1 (documentează commit hash exact — folosește HEAD dacă nu există tag stabil; totuși notează hash-ul pentru a reproduce identic pe celelalte noduri). make && cp microsocks /usr/local/bin/microsocks && chmod 755 /usr/local/bin/microsocks && rm -rf /tmp/microsocks. Verificare: /usr/local/bin/microsocks -h (afișează usage)."
    status: completed
  - id: 2.2.2
    content: "Pe hz.62: creare /etc/systemd/system/microsocks.service cu conținut: [Unit] Description=microsocks SOCKS5 proxy After=network-online.target Wants=network-online.target [Service] Type=simple ExecStart=/usr/local/bin/microsocks -i 10.0.1.62 -p 1080 User=nobody Group=nogroup Restart=always RestartSec=5 LimitNOFILE=65536 AmbientCapabilities= ProtectSystem=strict ProtectHome=yes NoNewPrivileges=yes PrivateTmp=yes [Install] WantedBy=multi-user.target. Apoi: systemctl daemon-reload && systemctl enable --now microsocks. Verificare: systemctl status microsocks → active (running) + ss -tlnp | grep 1080 → LISTEN pe 10.0.1.62:1080."
    status: completed
  - id: 2.2.3
    content: "Pe hz.62: ufw allow from 10.0.0.0/8 to any port 1080 proto tcp comment 'microsocks SOCKS5 proxy mesh'. Verificare: ufw status | grep 1080 → regulă ALLOW. DACĂ ufw nu e instalat/activ pe nod: iptables -A INPUT -s 10.0.0.0/8 -p tcp --dport 1080 -j ACCEPT && iptables-save > /etc/iptables/rules.v4."
    status: completed
  - id: 2.2.4
    content: "Validare proxy hz.62 de pe wapp-pro-app: (1) curl -x socks5://10.0.1.62:1080 -s -o /dev/null -w '%{http_code}' --connect-timeout 5 https://web.whatsapp.com → 200, (2) curl -x socks5://10.0.1.62:1080 -s ifconfig.me → 95.216.66.62, (3) latency check: time curl -x socks5://10.0.1.62:1080 -s -o /dev/null https://web.whatsapp.com — documentează timp total (așteptat < 500ms). Dacă exit IP NU este 95.216.66.62: BLOCKER."
    status: completed
  - id: 2.2.5
    content: "Repetă 2.2.1–2.2.4 pe hz.113: ACELAȘI commit hash microsocks (notat în 2.2.1), systemd bind 10.0.1.13:1080 (User=nobody, LimitNOFILE=65536, ProtectSystem=strict), UFW allow 1080. Validare: exit IP → 49.13.97.113."
    status: completed
  - id: 2.2.6
    content: "Repetă 2.2.1–2.2.4 pe hz.123: microsocks bind 10.0.1.5:1080, UFW allow 1080. Validare: exit IP → 94.130.68.123."
    status: completed
  - id: 2.2.7
    content: "Repetă 2.2.1–2.2.4 pe hz.164: microsocks bind 10.0.1.6:1080, UFW allow 1080. Validare: exit IP → 135.181.183.164."
    status: completed
  - id: 2.2.8
    content: "Deploy microsocks pe orchestrator: compilare cu ACELAȘI commit hash, systemd bind 10.0.1.18:1080. NOTĂ: orchestratorul este Hetzner Cloud (CX) — verifică build-essential/git disponibile (apt install dacă nu). Exit IP așteptat: 77.42.76.185, /24=77.42.76.0/24. microsocks este SINGURA componentă WAPP pe orchestrator. Validare: exit IP → 77.42.76.185."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.3 — DEPLOY MICROSOCKS PE NODURI PROXMOX (Tier 1)
  # Noduri: hz.118, hz.157, hz.215, hz.223, hz.247
  # ═══════════════════════════════════════════════════════════════
  - id: 2.3.1
    content: "SSH pe hz.118: compilare microsocks (ACELAȘI commit hash din 2.2.1), systemd bind 10.0.1.4:1080 (identic template 2.2.2, schimbă doar IP), UFW allow from 10.0.0.0/8 to port 1080. Validare: exit IP → 95.216.72.118."
    status: completed
  - id: 2.3.2
    content: "SSH pe hz.157 (verificat ONLINE în 2.0.5): compilare microsocks, systemd bind 10.0.1.3:1080, UFW allow 1080. Validare: exit IP → 95.216.225.157."
    status: completed
  - id: 2.3.3
    content: "SSH pe hz.215: compilare microsocks, systemd bind 10.0.1.9:1080, UFW allow 1080. NOTĂ CRITICĂ: hz.215 hostează LXC 105 (wapp-pro-app). microsocks rulează pe HOSTUL Proxmox (pid namespace host), NU în LXC. Bind pe 10.0.1.9 (IP host pe vSwitch) — LXC-ul are 10.0.1.105. Zero interferență. Validare: exit IP → 95.216.36.215."
    status: completed
  - id: 2.3.4
    content: "SSH pe hz.223: compilare microsocks, systemd bind 10.0.1.8:1080, UFW allow 1080. Validare: exit IP → 95.217.32.223."
    status: completed
  - id: 2.3.5
    content: "SSH pe hz.247: compilare microsocks, systemd bind 10.0.1.7:1080, UFW allow 1080. NOTĂ: hz.247 hostează și HAProxy VIP (10.0.1.10). microsocks bind pe 10.0.1.7 (IP host), HAProxy pe 10.0.1.10 (VIP). Zero conflict. Validare: exit IP → 95.216.68.247."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.3a — DEPLOY MICROSOCKS TIER 2 (hz.118-spare, 95.216.125.173)
  # IP suplimentar Hetzner pe hz.118, din /24 DIFERIT de host
  # ATENȚIE: hz.118 are LXC-uri active (100-103) — zero impact
  # ═══════════════════════════════════════════════════════════════
  - id: 2.3a.1
    content: "Pe hz.118: verificare IP suplimentar 95.216.125.173 deja configurat: ip addr show | grep 95.216.125.173. Dacă PREZENT: skip la 2.3a.2. Dacă ABSENT: (1) verifică MAC virtual din Hetzner Robot pentru IP 95.216.125.173 (documentat ca 00:50:56:00:78:74 — VERIFICĂ real!), (2) adăugare în /etc/network/interfaces FĂRĂ a modifica config-urile existente ale vmbr0 principal: auto vmbr0:1 + iface vmbr0:1 inet static + address 95.216.125.173/32 + up ip route add 95.216.125.161 dev vmbr0:1 + gateway 95.216.125.161. (3) ifup vmbr0:1. Verificare: ip addr show vmbr0 | grep 95.216.125.173 → prezent."
    status: completed
  - id: 2.3a.2
    content: "Pe hz.118: creare policy routing pentru outgoing pe 95.216.125.173. (1) grep -q hz118spare /etc/iproute2/rt_tables || echo '173 hz118spare' >> /etc/iproute2/rt_tables. (2) ip rule add from 95.216.125.173 table hz118spare 2>/dev/null || true. (3) ip route add default via 95.216.125.161 dev vmbr0 table hz118spare 2>/dev/null || true. (4) Persist în /etc/network/interfaces pe interfața vmbr0:1 cu post-up: post-up ip rule add from 95.216.125.173 table hz118spare + post-up ip route add default via 95.216.125.161 dev vmbr0 table hz118spare. Verificare CRITICĂ: curl --interface 95.216.125.173 -s ifconfig.me → 95.216.125.173 (NU 95.216.72.118)."
    status: completed
  - id: 2.3a.2b
    content: "Pe hz.118: VERIFICARE IMPACT ZERO PE LXC-URI EXISTENTE. Pentru fiecare LXC activ din audit 2.0.6: (1) pct exec <CTID> -- ping -c1 -W2 8.8.8.8 → PASS (outbound neschimbat), (2) dacă LXC are IP public (ex: 95.216.125.170 tecdocnode): curl din exterior către serviciul respectiv → răspuns normal. Policy routing cu 'from 95.216.125.173' afectează DOAR traficul originating de la .173 — alte IP-uri ale hostului sau ale LXC-urilor NU sunt afectate."
    status: completed
  - id: 2.3a.3
    content: "Pe hz.118: deploy a doua instanță microsocks. Mecanismul de exit IP: microsocks bind pe vSwitch (10.0.1.4:1081) pentru incoming, iar outgoing-ul va folosi IP-ul implicit al hostului (95.216.72.118) NU 95.216.125.173 — ASTA NU E CE VREM. Soluția corectă: folosire microsocks cu flag -b (outgoing bind): microsocks -i 10.0.1.4 -p 1081 -b 95.216.125.173. Flagul -b forțează outgoing connections pe 95.216.125.173, care apoi prin policy routing din 2.3a.2 iese pe internet prin ruta dedicată. Creare /etc/systemd/system/microsocks-spare.service: ExecStart=/usr/local/bin/microsocks -i 10.0.1.4 -p 1081 -b 95.216.125.173, User=nobody, Group=nogroup, Restart=always, RestartSec=5, LimitNOFILE=65536. systemctl daemon-reload && systemctl enable --now microsocks-spare. Verificare: ss -tlnp | grep 1081 → LISTEN pe 10.0.1.4:1081."
    status: completed
  - id: 2.3a.4
    content: "Pe hz.118: ufw allow from 10.0.0.0/8 to any port 1081 proto tcp comment 'microsocks-spare SOCKS5 Tier 2'. Verificare: ufw status | grep 1081."
    status: completed
  - id: 2.3a.5
    content: "Validare critică Tier 2 de pe wapp-pro-app: (1) curl -x socks5://10.0.1.4:1081 -s ifconfig.me → TREBUIE 95.216.125.173 (dacă returnează 95.216.72.118: policy routing SAU -b flag NU funcționează → BLOCKER). (2) curl -x socks5://10.0.1.4:1081 -s -o /dev/null -w '%{http_code}' https://web.whatsapp.com → 200. (3) Verificare /24 diferit: IP 95.216.125.173 este în 95.216.125.0/24, IP host 95.216.72.118 este în 95.216.72.0/24 — CONFIRMAT /24-uri diferite."
    status: completed
  - id: 2.3a.6
    content: "FALLBACK dacă microsocks -b NU funcționează (flag nesuportat în versiunea compilată): deploy microsocks-spare într-un network namespace dedicat. Comenzi: (1) ip netns add ns-spare, (2) ip link add veth-spare type veth peer name veth-spare-br, (3) ip link set veth-spare-br up, (4) ip link set veth-spare netns ns-spare, (5) ip netns exec ns-spare ip addr add 95.216.125.173/32 dev veth-spare, (6) ip netns exec ns-spare ip link set veth-spare up, (7) configurare routing în namespace. Execuție microsocks: ip netns exec ns-spare /usr/local/bin/microsocks -i 0.0.0.0 -p 1081 + redirecție port din vSwitch. NOTĂ: acest fallback este complex — verifică mai întâi -b. Documentează decizia."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.4 — HAPROXY ENTRIES PROXY MESH (26100–26110)
  # ═══════════════════════════════════════════════════════════════
  - id: 2.4.0
    content: "Creare artefact repo internalCMDB: deploy/haproxy/wapp-proxy-mesh.cfg cu 11 perechi frontend/backend. Formatul identic cu deploy/haproxy/wapp-pro-app.cfg (creat în Etapa 0+1 task 0.6.2). Conținut exact pentru fiecare port — exemplu frontend: frontend ft_socks_26100 / bind 10.0.1.10:26100 / mode tcp / option tcplog / timeout client 86400s / timeout connect 5s / default_backend bk_socks_26100. Backend: backend bk_socks_26100 / mode tcp / timeout server 86400s / timeout connect 5s / server hz-62-socks 10.0.1.62:1080 check inter 30s fall 3 rise 2. REPETĂ pentru 26101→10.0.1.13:1080, 26102→10.0.1.4:1080, 26103→10.0.1.5:1080, 26104→10.0.1.3:1080, 26105→10.0.1.6:1080, 26106→10.0.1.9:1080, 26107→10.0.1.8:1080, 26108→10.0.1.7:1080, 26109→10.0.1.18:1080, 26110→10.0.1.4:1081. IMPORTANT: TCP health check (check inter 30s fall 3 rise 2) pe fiecare backend — detectează microsocks crash."
    status: completed
  - id: 2.4.1
    content: "Pe hz.247: CITEȘTE config HAProxy existent (path-ul real, documentat în Etapa 0+1 audit 0.2.9). Append conținut din deploy/haproxy/wapp-proxy-mesh.cfg. Validare sintaxă ÎNAINTE de reload: haproxy -c -f /path/to/haproxy.cfg → zero erori. Dacă erori: fixează și re-validează."
    status: completed
  - id: 2.4.2
    content: "Pe hz.247: systemctl reload haproxy. Verificare: (1) systemctl status haproxy → active (running), (2) journalctl -u haproxy --since '1 min ago' → zero erori, (3) ss -tlnp | grep -E '2610[0-9]|26110' → 11 porturi LISTEN pe 10.0.1.10."
    status: completed
  - id: 2.4.3
    content: "Verificare serviciile EXISTENTE (Etapa 0+1) NU sunt afectate de reload: (1) curl -sI https://infraq.app/wapp/v1/health → HTTP 502 (rută activă, backend absent — identic cu înainte), (2) curl -so /dev/null -w '%{http_code}' http://10.0.1.10:26010/ → 000 sau 502 (identic). DACĂ oricare returnează 404 sau altceva: ROLLBACK → cp /etc/haproxy/haproxy.cfg.bak-etapa2-* /etc/haproxy/haproxy.cfg && systemctl reload haproxy."
    status: completed
  - id: 2.4.4
    content: "Verificare FIECARE proxy de pe wapp-pro-app: for port in $(seq 26100 26110); do echo -n \"Port $port: \"; curl -x socks5://10.0.1.10:$port -s -o /dev/null -w '%{http_code}' --connect-timeout 5 https://web.whatsapp.com; echo; done — TOATE 11 trebuie 200. Dacă vreunul eșuează: debug pe backend-ul respectiv (ssh pe nod, verifică microsocks, verifică UFW)."
    status: completed
  - id: 2.4.5
    content: "Verificare exit IP pe FIECARE proxy — confirmare /24-uri DISTINCTE: for port in $(seq 26100 26110); do echo -n \"Port $port → \"; curl -x socks5://10.0.1.10:$port -s ifconfig.me; done — documentează tabel port→IP. Validează: (1) 11 IP-uri unice, (2) 11 /24-uri distincte, (3) port 26110 → 95.216.125.173 (NU 95.216.72.118)."
    status: completed
  - id: 2.4.6
    content: "Test izolare Tier 1 vs Tier 2 pe hz.118: port 26102 (Tier 1, host IP) → 95.216.72.118 (95.216.72.0/24). Port 26110 (Tier 2, spare IP) → 95.216.125.173 (95.216.125.0/24). Confirmă /24-uri DIFERITE pe același hardware fizic."
    status: completed
  - id: 2.4.7
    content: "Test latency proxy mesh de pe wapp-pro-app: for port in $(seq 26100 26110); do echo -n \"Port $port: \"; curl -x socks5://10.0.1.10:$port -s -o /dev/null -w '%{time_total}s' https://web.whatsapp.com; echo; done — documentează latency per proxy. Spec §2.2: < 2ms overhead vSwitch (total request time include WhatsApp RTT ~200-500ms). Verificare: niciun proxy nu are latency aberantă (>2x media)."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.5 — SEED PROXY_NODES ÎN DB (evolution_wapp.wapp.proxy_nodes)
  # ATENȚIE: tabelul poate NU exista dacă Drizzle migration (Etapa 3) nu a rulat
  # ═══════════════════════════════════════════════════════════════
  - id: 2.5.0
    content: "VERIFICARE PRE-CONDIȚIE: tabelul wapp.proxy_nodes EXISTĂ? psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c '\\dt wapp.proxy_nodes' — dacă returnează 'Did not find any relation': trebuie creat manual (2.5.0a). Dacă tabelul există: skip la 2.5.1."
    status: completed
  - id: 2.5.0a
    content: "DOAR DACĂ tabelul NU există (2.5.0 confirmat absent): creare manuală cu SQL conform schema Drizzle din doc §4.1 linii 1452-1470. SQL: CREATE TABLE wapp.proxy_nodes (id UUID PRIMARY KEY DEFAULT gen_random_uuid(), node_alias TEXT NOT NULL UNIQUE, public_ip TEXT NOT NULL, subnet_24 TEXT NOT NULL, tier INTEGER NOT NULL DEFAULT 1, vswitch_ip TEXT NOT NULL, haproxy_vip TEXT NOT NULL DEFAULT '10.0.1.10', haproxy_port INTEGER NOT NULL, socks_port INTEGER NOT NULL DEFAULT 1080, max_slots INTEGER NOT NULL DEFAULT 2, used_slots INTEGER NOT NULL DEFAULT 0, is_healthy BOOLEAN NOT NULL DEFAULT true, last_health_check TIMESTAMPTZ, is_local BOOLEAN NOT NULL DEFAULT false, metadata JSONB, created_at TIMESTAMPTZ NOT NULL DEFAULT now()); Verificare: \\dt wapp.proxy_nodes → tabel prezent. NOTĂ: Drizzle migration din Etapa 3 va face CREATE TABLE IF NOT EXISTS sau va detecta tabelul existent — zero conflict."
    status: completed
  - id: 2.5.1
    content: "INSERT 11 proxy nodes. SQL exact: INSERT INTO wapp.proxy_nodes (node_alias, public_ip, subnet_24, tier, vswitch_ip, haproxy_port, socks_port, max_slots) VALUES ('hz-62', '95.216.66.62', '95.216.66.0/24', 1, '10.0.1.62', 26100, 1080, 2), ('hz-113', '49.13.97.113', '49.13.97.0/24', 1, '10.0.1.13', 26101, 1080, 2), ('hz-118', '95.216.72.118', '95.216.72.0/24', 1, '10.0.1.4', 26102, 1080, 2), ('hz-123', '94.130.68.123', '94.130.68.0/24', 1, '10.0.1.5', 26103, 1080, 2), ('hz-157', '95.216.225.157', '95.216.225.0/24', 1, '10.0.1.3', 26104, 1080, 2), ('hz-164', '135.181.183.164', '135.181.183.0/24', 1, '10.0.1.6', 26105, 1080, 2), ('hz-215', '95.216.36.215', '95.216.36.0/24', 1, '10.0.1.9', 26106, 1080, 2), ('hz-223', '95.217.32.223', '95.217.32.0/24', 1, '10.0.1.8', 26107, 1080, 2), ('hz-247', '95.216.68.247', '95.216.68.0/24', 1, '10.0.1.7', 26108, 1080, 2), ('orchestrator', '77.42.76.185', '77.42.76.0/24', 1, '10.0.1.18', 26109, 1080, 2), ('hz-118-spare', '95.216.125.173', '95.216.125.0/24', 2, '10.0.1.4', 26110, 1081, 2);"
    status: completed
  - id: 2.5.2
    content: "Verificare seed: psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SET search_path TO wapp; SELECT node_alias, public_ip, subnet_24, tier, vswitch_ip, haproxy_port, socks_port, max_slots, used_slots, is_healthy FROM proxy_nodes ORDER BY tier, haproxy_port;' → 11 rânduri cu date corecte."
    status: completed
  - id: 2.5.3
    content: "Verificare uniqueness /24: psql ... -c 'SELECT subnet_24, COUNT(*) FROM wapp.proxy_nodes GROUP BY subnet_24 HAVING COUNT(*) > 1;' → zero rânduri (niciun /24 duplicat)."
    status: completed
  - id: 2.5.4
    content: "Verificare uniqueness node_alias: psql ... -c 'SELECT node_alias, COUNT(*) FROM wapp.proxy_nodes GROUP BY node_alias HAVING COUNT(*) > 1;' → zero rânduri."
    status: completed
  - id: 2.5.5
    content: "Verificare corelație port↔nod corectă: psql ... -c 'SELECT haproxy_port, node_alias, vswitch_ip, socks_port FROM wapp.proxy_nodes ORDER BY haproxy_port;' — compară cu tabelul §3.3 din doc (linii 1394-1406): 26100→hz-62→10.0.1.62:1080, ..., 26110→hz-118-spare→10.0.1.4:1081. FIECARE rând trebuie să corespundă exact."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SPRINT 2.6 — REPO ARTIFACTS + CMDB UPDATE
  # Versiune controlată, reproducibilitate, documentare
  # ═══════════════════════════════════════════════════════════════
  - id: 2.6.1
    content: "Creare deploy/configs/microsocks/microsocks.service.template în repo internalCMDB — template systemd unit parametrizat cu {{BIND_IP}} și {{BIND_PORT}}. Identic cu unit-ul din 2.2.2 dar cu variabile. Scop: reproducibilitate la adăugarea de noi proxy nodes în viitor."
    status: completed
  - id: 2.6.2
    content: "Creare deploy/configs/microsocks/microsocks-spare.service.template — varianta Tier 2 cu -b {{OUTGOING_IP}}."
    status: completed
  - id: 2.6.3
    content: "Actualizare shared_service_seed.py din internalCMDB: proxy nodes adăugați în Etapa 0+1 task 1.6.3 ca metadata → actualizare status la 'deployed' sau echivalent, adăugare microsocks_commit_hash din 2.2.1 pentru traceability."
    status: completed
  - id: 2.6.4
    content: "Documentare în commit message sau CHANGELOG: microsocks commit hash pinned, lista completă 11 noduri, porturile 26100–26110, mapping complet port→nod→IP→/24."
    status: completed

  # ═══════════════════════════════════════════════════════════════
  # SMOKE TESTS — VALIDARE COMPLETĂ PROXY MESH
  # ═══════════════════════════════════════════════════════════════
  - id: smoke.1
    content: "Smoke 1: De pe wapp-pro-app: curl -x socks5://10.0.1.10:26100 -s ifconfig.me → 95.216.66.62 (hz.62, 95.216.66.0/24)"
    status: completed
  - id: smoke.2
    content: "Smoke 2: curl -x socks5://10.0.1.10:26101 -s ifconfig.me → 49.13.97.113 (hz.113, 49.13.97.0/24)"
    status: completed
  - id: smoke.3
    content: "Smoke 3: curl -x socks5://10.0.1.10:26102 -s ifconfig.me → 95.216.72.118 (hz.118, 95.216.72.0/24)"
    status: completed
  - id: smoke.4
    content: "Smoke 4: curl -x socks5://10.0.1.10:26103 -s ifconfig.me → 94.130.68.123 (hz.123, 94.130.68.0/24)"
    status: completed
  - id: smoke.5
    content: "Smoke 5: curl -x socks5://10.0.1.10:26104 -s ifconfig.me → 95.216.225.157 (hz.157, 95.216.225.0/24)"
    status: completed
  - id: smoke.6
    content: "Smoke 6: curl -x socks5://10.0.1.10:26105 -s ifconfig.me → 135.181.183.164 (hz.164, 135.181.183.0/24)"
    status: completed
  - id: smoke.7
    content: "Smoke 7: curl -x socks5://10.0.1.10:26106 -s ifconfig.me → 95.216.36.215 (hz.215, 95.216.36.0/24)"
    status: completed
  - id: smoke.8
    content: "Smoke 8: curl -x socks5://10.0.1.10:26107 -s ifconfig.me → 95.217.32.223 (hz.223, 95.217.32.0/24)"
    status: completed
  - id: smoke.9
    content: "Smoke 9: curl -x socks5://10.0.1.10:26108 -s ifconfig.me → 95.216.68.247 (hz.247, 95.216.68.0/24)"
    status: completed
  - id: smoke.10
    content: "Smoke 10: curl -x socks5://10.0.1.10:26109 -s ifconfig.me → 77.42.76.185 (orchestrator, 77.42.76.0/24)"
    status: completed
  - id: smoke.11
    content: "Smoke 11 (Tier 2 CRITIC): curl -x socks5://10.0.1.10:26110 -s ifconfig.me → 95.216.125.173 (hz.118-spare, 95.216.125.0/24 — DIFERIT de 95.216.72.0/24)"
    status: completed
  - id: smoke.12
    content: "Smoke 12: WhatsApp reachability all: for port in $(seq 26100 26110); do echo -n \"$port: \"; curl -x socks5://10.0.1.10:$port -s -o /dev/null -w '%{http_code}' --connect-timeout 10 https://web.whatsapp.com; echo; done → 11× HTTP 200"
    status: completed
  - id: smoke.13
    content: "Smoke 13: 11 /24-uri distincte: for port in $(seq 26100 26110); do curl -x socks5://10.0.1.10:$port -s ifconfig.me; done | awk -F. '{print $1\".\"$2\".\"$3\".0/24\"}' | sort -u | wc -l → 11"
    status: completed
  - id: smoke.14
    content: "Smoke 14: DB seed: psql -h 10.0.1.107 -U evo_wapp -d evolution_wapp -c 'SELECT COUNT(*) FROM wapp.proxy_nodes;' → 11"
    status: completed
  - id: smoke.15
    content: "Smoke 15: Toate microsocks systemd active: for node in hz.62 hz.113 hz.118 hz.123 hz.157 hz.164 hz.215 hz.223 hz.247 orchestrator; do echo -n \"$node: \"; ssh $node systemctl is-active microsocks; done → 10× active. ssh hz.118 systemctl is-active microsocks-spare → active."
    status: completed
  - id: smoke.16
    content: "Smoke 16: HAProxy backends healthy: ssh hz.247 'echo show stat | socat /var/run/haproxy.sock stdio 2>/dev/null || echo show stat | socat /var/lib/haproxy/stats stdio' | grep -c 'socks.*UP' → 11 (sau verifică prin HAProxy stats page dacă activă)."
    status: completed
  - id: smoke.17
    content: "Smoke 17: Servicii Etapa 0+1 NEAFECTATE post-reload HAProxy: curl -sI https://infraq.app/wapp/v1/health → HTTP 502 (identic pre-Etapa 2, backend absent este expected)."
    status: completed
  - id: smoke.18
    content: "Smoke 18: LXC-uri hz.118 NEAFECTATE: ssh hz.118 'for ct in 100 101 102 103; do pct exec $ct -- ping -c1 -W2 8.8.8.8 2>/dev/null && echo \"LXC $ct: PASS\" || echo \"LXC $ct: SKIP/DOWN\"; done' — LXC-uri active din audit 2.0.6 trebuie să aibă PASS."
    status: completed
isProject: false
---

# WAPP Pro App — Plan Implementare Etapa 2: PROXY MESH

## SCOP

Deploy-ul complet al rețelei de proxy SOCKS5 distribuite pe 11 noduri cluster (10 Tier 1 + 1 Tier 2), cu rutare prin HAProxy VIP și seed în baza de date. La finalul Etapei 2, fiecare instanță WhatsApp poate fi alocată pe un IP public din 11 /24-uri distincte — fundamentul strategiei anti-ban.

## PRE-CONDIȚII (din Etapa 0+1 — verificate explicit în Sprint 2.0)

- LXC 105 (wapp-pro-app) operațional pe hz.215, IP 10.0.1.105
- HAProxy pe hz.247 funcțional (porturile 26010–26013 deja configurate)
- SSH mesh complet (acces de pe wapp-pro-app la toate nodurile cluster)
- vSwitch VLAN 4000 activ cel puțin pe hz.215 și orchestrator
- DB evolution_wapp cu schema wapp pe postgres-main (10.0.1.107)
- hz.157 host online (Tier 1 proxy node)

## DIRECTIVE ANTI-HALUCINARE (identice Etapa 0+1)

1. **AUDIT FIRST** — nu modifica nimic fără a citi starea reală
2. **ZERO PRESUPUNERI** — verifică totul (vSwitch, porturi, IP-uri, firewall)
3. **ZERO INVENȚII** — toate valorile din docs/wapp_pro_app.md §3.3 + §9
4. **IMPLEMENTARE COMPLETĂ** — fiecare nod cu microsocks + systemd + UFW + validare
5. **BACKUP BEFORE MODIFY** — backup HAProxy config înainte de orice modificare
6. **VERSION PIN** — microsocks compilat de la același commit pe toate nodurile
7. **ZERO COLLATERAL** — verificare impact zero pe servicii/LXC-uri existente

## REFERINȚE ÎN DOCUMENT MASTER (wapp_pro_app.md)

- §2.1 — Diagrama completă: linii 1234–1285 (mapping complet port→nod→IP)
- §3.3 — Porturi HAProxy SOCKS5: linii 1392–1411
- §9 — PROXY MESH complet: linii 1836–1914
- §9.2.1 — Inventar /24-uri: linii 1848–1863
- §9.2.2 — IP-uri suplimentare hz.118: linii 1865–1890
- §9.2.3 — Tier system: linii 1892–1902
- §9.3 — Alocare la onboarding: linii 1904–1906
- §9.4 — Health check și failover: linii 1908–1912
- §4.1 — Schema Drizzle proxy_nodes: linii 1452–1470
- §C Sprint 2.1–2.5 — Task-uri doc: linii 2472–2530
- GAP-12 — Firewall LXC: linii 2279–2290 (outbound to 10.0.1.10 for proxy mesh)

## GAP-URI IDENTIFICATE ȘI REZOLVATE ÎN ACEST PLAN

| # | Gap | Impact | Rezolvare |
|---|-----|--------|-----------|
| G1 | Doc §C Sprint 2.5 presupune tabel wapp.proxy_nodes existent, dar Drizzle migration este în Etapa 3 | INSERT eșuează | Sprint 2.5.0/2.5.0a: verificare + CREATE TABLE manual dacă absent |
| G2 | Doc nu menționează backup HAProxy pre-modificare | Risc pierdere config funcțional | Sprint 2.0.2: backup explicit |
| G3 | Doc nu verifică porturi 1080/1081 neocupate pre-deploy | Conflict bind microsocks | Sprint 2.0.3/2.0.4: audit porturi |
| G4 | Doc nu verifică hz.157 online (are LXC-uri stopped) | microsocks deploy eșuează | Sprint 2.0.5: verificare explicit |
| G5 | microsocks git clone fără version pin | Builds nereproduse | Sprint 2.2.1: documentare commit hash, replicare pe toate nodurile |
| G6 | Doc nu verifică impact pe LXC-uri hz.118 (active: 100-103) | Policy routing poate afecta traficul LXC-urilor | Sprint 2.0.6 + 2.3a.2b: audit + verificare impact zero |
| G7 | Doc ambiguu pe mecanismul exit IP Tier 2 (network namespace SAU ip rule) | Implementare incertă | Sprint 2.3a.3: soluție definitivă cu microsocks -b flag + policy routing |
| G8 | Doc nu creează repo artifacts (HAProxy cfg, systemd templates) | Lipsă version control | Sprint 2.6: deploy/haproxy/wapp-proxy-mesh.cfg + templates systemd |
| G9 | HAProxy fără health checks pe backends SOCKS5 | Rutare la backend mort | Sprint 2.4.0: check inter 30s fall 3 rise 2 pe fiecare backend |
| G10 | Doc nu verifică servicii Etapa 0+1 neafectate post-reload HAProxy | Regresie silențioasă | Sprint 2.4.3 + smoke.17: test explicit |
| G11 | Doc nu validează latency proxy mesh | Spec §2.2 cere < 2ms overhead | Sprint 2.4.7: test latency per proxy |
| G12 | systemd unit fără hardening (ProtectSystem, NoNewPrivileges, etc.) | Security posture slabă | Sprint 2.2.2: unit template cu hardening complet |
| G13 | Doc nu actualizează CMDB seed post-deploy | Metadata stale | Sprint 2.6.3: update shared_service_seed.py |
| G14 | Doc nu verifică corelație port↔nod în DB vs HAProxy | Date inconsistente | Sprint 2.5.5: cross-check explicit |
| G15 | HAProxy fără `timeout connect` explicit | Folosește default, dar explicit e best practice | Sprint 2.4.0: adăugat `timeout connect 5s` pe fiecare frontend/backend |
| G16 | Health check aplicativ §9.4 (`health:check-proxies` cron 5min) nu e menționat ca deferred | Confuzie scope Etapa 2 vs 3 | Secțiune dedicată "Cerințe deferred la Etapa 3" |

## SPRINTURI

### Sprint 2.0 — Pre-condiții și backup (6 tasks)
Verificare Etapa 0+1 funcțională, backup HAProxy, audit porturi 1080/1081, verificare hz.157 online, audit LXC-uri hz.118.

### Sprint 2.1 — Audit vSwitch (5 tasks)
Verificare/configurare vSwitch VLAN 4000 pe toate 10 noduri, validare ping mesh complet.

### Sprint 2.2 — Deploy microsocks noduri Docker Tier 1 (8 tasks)
hz.62, hz.113, hz.123, hz.164, orchestrator — compilare cu version pin, systemd hardened, UFW, validare exit IP + latency.

### Sprint 2.3 — Deploy microsocks noduri Proxmox Tier 1 (5 tasks)
hz.118, hz.157, hz.215, hz.223, hz.247 — identic Sprint 2.2 cu note specifice (hz.215 hostează LXC 105, hz.247 hostează HAProxy VIP).

### Sprint 2.3a — Deploy microsocks Tier 2 hz.118-spare (7 tasks)
IP suplimentar 95.216.125.173, policy routing, microsocks -b flag, verificare impact zero LXC-uri, fallback network namespace.

### Sprint 2.4 — HAProxy entries proxy mesh (8 tasks)
Repo artifact + 11 frontend/backend cu TCP health checks, timeout 86400s, validare exit IP + latency + non-regresie Etapa 0+1.

### Sprint 2.5 — Seed proxy_nodes în DB (7 tasks)
Verificare/creare tabel, INSERT 11 rânduri, validare uniqueness /24 + node_alias + corelație port↔nod.

### Sprint 2.6 — Repo artifacts + CMDB update (4 tasks)
Templates systemd, HAProxy cfg version-controlled, CMDB seed update, documentare commit hash.

## CERINȚE DEFERRED LA ETAPA 3 (acknowledged, nu în scope Etapa 2)

- **Health check aplicativ (§9.4 + §6.2)**: BullMQ cron `health:check-proxies` la `*/5 * * * *` care face `curl -x socks5://VIP:PORT https://web.whatsapp.com` și actualizează `is_healthy`/`last_health_check` în DB. Implementare în codul Gateway (Sprint 3.4+). Etapa 2 pune doar infrastructura (microsocks + HAProxy TCP checks). Etapa 3 adaugă layer-ul aplicativ.
- **HAProxy TCP check vs SOCKS5 protocol check**: HAProxy folosește TCP connect check (`check inter 30s`), suficient pentru microsocks (dacă portul e deschis, microsocks funcționează). Verificare protocol-level SOCKS5 (handshake `\x05\x01\x00` → `\x05\x00`) este opțională și se poate adăuga ulterior cu `option tcp-check` dacă se observă false-positives.

### Smoke Tests (18 tests)
Exit IP per port (11), WhatsApp reachability (1), /24 uniqueness (1), DB seed (1), systemd active (1), HAProxy backends UP (1), non-regresie Etapa 0+1 (1), LXC-uri hz.118 neafectate (1).
