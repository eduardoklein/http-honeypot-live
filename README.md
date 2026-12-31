Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 78. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 0. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T00:38:42 | 45.79.181.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T00:34:32 | 45.56.79.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T00:23:48 | 80.94.95.0/24 | `` | `???/*??????Cookie: mstshash=Administr` | Non-HTTP probe |
| 2026-12-31T00:15:16 | 89.117.49.0/24 | `GET` | `/api/v1/version` | Other scan |
| 2026-12-31T00:15:16 | 89.117.49.0/24 | `GET` | `/api/v1/version` | Other scan |
| 2026-12-31T00:15:15 | 89.117.49.0/24 | `GET` | `/@vite/client` | Other scan |
| 2026-12-30T23:48:29 | 172.104.11.0/24 | `` | `????` | Non-HTTP probe |
| 2026-12-30T23:48:28 | 172.104.11.0/24 | `` | `????` | Non-HTTP probe |
| 2026-12-30T23:35:46 | 172.236.228.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T23:34:35 | 45.33.12.0/24 | `` | `???&!??????Cookie: mstshash=` | Non-HTTP probe |
| 2026-12-30T23:33:30 | 45.33.12.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T23:29:37 | 223.123.34.0/24 | `GET` | `/boaform/admin/formLogin?username=ec8&psd=ec8` | CMS or admin probe |
| 2026-12-30T23:14:03 | 103.170.40.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T23:08:12 | 109.105.209.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T22:38:06 | 198.235.24.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T22:36:02 | 66.228.53.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T22:34:26 | 45.56.79.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T22:30:20 | 66.240.205.0/24 | `` | `Gh0st????????x?KS??????????@?Q????H????e&?*?$&g+?2???00??rc??????\?&??K7???n?9?n` | Non-HTTP probe |
| 2026-12-30T22:29:50 | 209.38.81.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-30T22:29:50 | 209.38.81.0/24 | `GET` | `/` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 47 |
| Non-HTTP probe (T1595) | 12 |
| CMS or admin probe (T1595.003) | 10 |
| MCP server probe (T1595.003) | 8 |
| Command injection (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 32 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 9 |
| `/favicon.ico` | 4 |
| `/api/v1/version` | 4 |
| `/api/mcp` | 2 |
| `/mcp/` | 2 |
| `/mcp` | 2 |
| `/sse` | 2 |
| `/robots.txt` | 2 |
| `/graphql` | 2 |
| `/@vite/client` | 2 |
| `????` | 2 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 1 |
| `????????????????????h????K??L????T5l??b??oB ?%?sSrV?Pv?j???????sd?=ud???E?%??&??` | 1 |
| `???+&??????Cookie: mstshash=zgrab` | 1 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0` | 16 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 15 |
| `-` | 14 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 8 |
| `Mozilla/5.0 zgrab/0.x` | 5 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 4 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 2 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 2 |
| `Mozilla/5.0 (compatible; kx360/1.0)` | 2 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/14` | 2 |
| `Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chro` | 1 |
| `Mozilla/5.0 (Linux; Android 7.0; Redmi Note 4) AppleWebKit/537.36 (KHTML, like G` | 1 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, lik` | 1 |
| `WeberBot/0.1 (+https://example.org/scan)` | 1 |

## Top source networks

| Network | Requests |
|---|---|
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 120.48.101.0/24 | 3 |
| 172.104.11.0/24 | 3 |
| 209.38.81.0/24 | 3 |
| 89.117.49.0/24 | 3 |
| 181.225.102.0/24 | 2 |
| 198.235.24.0/24 | 2 |
| 172.236.228.0/24 | 2 |
| 2.26.172.0/24 | 2 |
| 3.111.4.0/24 | 2 |
| 205.210.31.0/24 | 2 |
| 85.217.149.0/24 | 2 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-30 | 72 |
| 2026-12-31 | 6 |

