Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 15. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 0. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-30T18:57:01 | 64.205.72.0/24 | `GET` | `/sse` | Other scan |
| 2026-12-30T18:57:01 | 64.205.72.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T18:57:01 | 64.205.72.0/24 | `GET` | `/mcp` | Other scan |
| 2026-12-30T18:57:01 | 64.205.72.0/24 | `GET` | `/mcp/` | Other scan |
| 2026-12-30T18:57:01 | 64.205.72.0/24 | `GET` | `/api/mcp` | Other scan |
| 2026-12-30T18:57:00 | 64.205.72.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-30T18:57:00 | 64.205.72.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T18:56:22 | 69.5.169.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T18:46:44 | 172.236.228.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T18:38:09 | 118.71.250.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T18:04:04 | 73.131.79.0/24 | `POST` | `/cgi-bin/luci/;stok=/locale?form=country` | Command injection |
| 2026-12-30T17:54:56 | 181.225.102.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T17:51:04 | 45.87.43.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T17:01:07 | 198.235.24.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T16:48:53 | 181.225.102.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 12 |
| CMS or admin probe (T1595.003) | 2 |
| Command injection (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 7 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 2 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 1 |
| `/favicon.ico` | 1 |
| `/api/mcp` | 1 |
| `/mcp/` | 1 |
| `/mcp` | 1 |
| `/sse` | 1 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 8 |
| `Mozilla/5.0` | 3 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 1 |
| `-` | 1 |
| `Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chro` | 1 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 1 |

## Top source networks

| Network | Requests |
|---|---|
| 64.205.72.0/24 | 7 |
| 181.225.102.0/24 | 2 |
| 198.235.24.0/24 | 1 |
| 45.87.43.0/24 | 1 |
| 73.131.79.0/24 | 1 |
| 118.71.250.0/24 | 1 |
| 172.236.228.0/24 | 1 |
| 69.5.169.0/24 | 1 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-30 | 15 |

