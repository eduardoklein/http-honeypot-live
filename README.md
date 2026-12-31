Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 270. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 1. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T14:55:30 | 45.79.181.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T14:42:12 | 20.64.96.0/24 | `GET` | `/portal/redlion` | Self-identified scanner |
| 2026-12-31T14:39:01 | 91.92.47.0/24 | `GET` | `/(X(A))/DmnELV:%E2%80%9D,1)%E2%80%A8%23If%20P=0%E2%80%A8End%20Sub%E2%80%A8Shared` | Path traversal |
| 2026-12-31T14:30:49 | 164.90.204.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2026-12-31T14:30:48 | 164.90.204.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T14:20:31 | 181.208.36.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T14:18:47 | 37.46.133.0/24 | `` | `????5???1???S?????*?f-????M?R)'???T_?m?,?dR ??Y???6` | TLS on the HTTP port |
| 2026-12-31T14:18:30 | 187.124.243.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2026-12-31T14:18:30 | 187.124.243.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2026-12-31T14:13:40 | 45.194.92.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T14:09:10 | 47.242.74.0/24 | `GET` | `/redoc` | Other scan |
| 2026-12-31T14:09:10 | 47.242.74.0/24 | `GET` | `/docs` | Other scan |
| 2026-12-31T14:09:10 | 47.242.74.0/24 | `GET` | `/health` | Other scan |
| 2026-12-31T14:09:10 | 47.242.74.0/24 | `GET` | `/healthz` | Other scan |
| 2026-12-31T14:09:10 | 47.242.74.0/24 | `GET` | `/api/v1` | Product fingerprinting |
| 2026-12-31T14:09:09 | 47.242.74.0/24 | `GET` | `/v1/models` | Product fingerprinting |
| 2026-12-31T14:09:09 | 47.242.74.0/24 | `GET` | `/api/` | Other scan |
| 2026-12-31T14:09:09 | 47.242.74.0/24 | `GET` | `/swagger.json` | Other scan |
| 2026-12-31T14:09:09 | 47.242.74.0/24 | `GET` | `/openapi.json` | Other scan |
| 2026-12-31T14:08:12 | 47.242.74.0/24 | `GET` | `/` | Home page visit |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Home page visit (T1595) | 80 |
| Self-identified scanner (T1595) | 51 |
| Product fingerprinting (T1595.002) | 31 |
| TLS on the HTTP port (T1595) | 28 |
| Other protocol probe (T1595) | 28 |
| CMS or admin probe (T1595.003) | 19 |
| MCP server probe (T1595.003) | 12 |
| Other scan (T1595) | 8 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Secret hunting (T1552.001) | 2 |
| Open proxy check (T1090) | 2 |
| Path traversal (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 103 |
| `/favicon.ico` | 17 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 15 |
| `/api/v1/version` | 6 |
| `/@vite/client` | 4 |
| `????` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/robots.txt` | 2 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 2 |
| `/graphql` | 2 |
| `???&!??????Cookie: mstshash=` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `-` | 80 |
| `Mozilla/5.0` | 30 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 22 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Mozilla/5.0 zgrab/0.x` | 20 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 19 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `Go-http-client/1.1` | 9 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 4 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 4 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 4 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:71.0) Gecko/20100101 Firefox/71.0` | 3 |

## Top source networks

| Network | Requests |
|---|---|
| 134.122.66.0/24 | 36 |
| 47.242.74.0/24 | 10 |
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
| 45.194.92.0/24 | 5 |
| 2.26.172.0/24 | 4 |
| 172.104.11.0/24 | 4 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 198 |
| 2026-12-30 | 72 |

