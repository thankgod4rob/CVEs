Proof of concept (PoC) exploits for some CVEs I thought looked cool, everything authored by me

| CVE | Software | Description | Added |
|-----|----------|-------------|------------|
| [CVE-2026-42356](CVE-2026-42356-apache-httpd-rce/) | Apache HTTPD 2.4.60-2.4.68 | Wrong handler on internal redirect leads to RCE | 2026-10-02 |
| [CVE-2026-133538](komodo/CVE-2026-133538.py) | Komodo ≤2.3.4 | Default/placeholder `KOMODO_JWT_SECRET` — pre-auth token forgery | 2026-12-11 |
| [CVE-2026-133539](komodo/CVE-2026-133539.py) | Komodo Periphery v1.19.5 | Unauthenticated HTTP RPC — pre-auth root RCE | 2026-12-11 |
| [CVE-2026-133540](komodo/) | Komodo ≤2.3.4 | Deployment `docker run` shell injection (extra args, command, network, env) | 2026-12-11 |
| [CVE-2026-133541](komodo/CVE-2026-133541.py) | Komodo ≤2.3.4 | Git branch argument injection — RCE via `--config core.hooksPath` | 2026-12-11 |
| [CVE-2026-133542](komodo/CVE-2026-133542.py) | Komodo ≤2.3.4 | DOM-based XSS via `/login?backto=` — session hijack | 2026-12-11 |
| [CVE-2026-133543](komodo/CVE-2026-133543.py) | Komodo ≤2.3.4 | Cleartext JWT transport and one-day token lifetime | 2026-12-11 |
| [CVE-2026-133544](komodo/CVE-2026-133544.py) | Komodo ≤2.3.4 | No server-side session or JWT revocation | 2026-12-11 |
| [CVE-2026-133546](komodo/CVE-2026-133546.py) | Komodo ≤2.3.4 | Disabled user can perform account management via `/auth` | 2026-12-11 |
