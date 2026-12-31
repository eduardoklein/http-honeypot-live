Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 249. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 1. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T13:47:56 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2026-12-31T13:47:54 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2026-12-31T13:38:19 | 172.239.64.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:37:44 | 69.164.217.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T13:25:38 | 106.75.65.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2026-12-31T13:25:37 | 106.75.65.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:25:37 | 106.75.65.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:25:35 | 106.75.65.0/24 | `GET` | `/v1` | Product fingerprinting |
| 2026-12-31T13:25:33 | 106.75.65.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:25:32 | 106.75.65.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:25:32 | 106.75.65.0/24 | `GET` | `/version` | Product fingerprinting |
| 2026-12-31T13:25:31 | 106.75.65.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T13:08:27 | 45.168.113.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T13:01:18 | 64.227.36.0/24 | `GET` | `/.git/config` | Secret hunting |
| 2026-12-31T12:35:37 | 172.236.228.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T12:34:33 | 72.14.178.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T12:14:54 | 77.239.112.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T11:50:09 | 139.59.58.0/24 | `GET` | `/aab8` | Self-identified scanner |
| 2026-12-31T11:50:08 | 139.59.58.0/24 | `GET` | `/aaa9` | Self-identified scanner |
| 2026-12-31T11:49:42 | 185.247.137.0/24 | `GET` | `/` | Home page visit |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Home page visit (T1595) | 74 |
| Self-identified scanner (T1595) | 50 |
| Other protocol probe (T1595) | 28 |
| TLS on the HTTP port (T1595) | 27 |
| Product fingerprinting (T1595.002) | 27 |
| CMS or admin probe (T1595.003) | 18 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Secret hunting (T1552.001) | 2 |
| Open proxy check (T1090) | 2 |
| Other scan (T1595) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 98 |
| `/favicon.ico` | 16 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 14 |
| `/api/v1/version` | 5 |
| `????` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/@vite/client` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/robots.txt` | 2 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 2 |
| `/graphql` | 2 |
| `???&!??????Cookie: mstshash=` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `-` | 79 |
| `Mozilla/5.0` | 26 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 21 |
| `Mozilla/5.0 zgrab/0.x` | 19 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 17 |
| `Go-http-client/1.1` | 9 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 4 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 4 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 4 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 3 |
| `Mozilla/5.0 (compatible; kx360/1.0)` | 2 |

## Top source networks

| Network | Requests |
|---|---|
| 134.122.66.0/24 | 36 |
| 172.236.228.0/24 | 9 |
| 216.180.246.0/24 | 9 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 65.49.1.0/24 | 6 |
| 167.94.146.0/24 | 6 |
| 2.26.172.0/24 | 4 |
| 45.194.92.0/24 | 4 |
| 172.104.11.0/24 | 4 |
| 45.33.14.0/24 | 4 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 177 |
| 2026-12-30 | 72 |

