Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 706. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T22:54:55 | 173.249.37.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T22:54:54 | 173.249.37.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Product fingerprinting |
| 2026-12-31T22:34:25 | 104.237.145.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T22:28:47 | 157.245.245.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2026-12-31T22:28:46 | 157.245.245.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T22:28:22 | 157.245.245.0/24 | `GET` | `/robots.txt` | Home page visit |
| 2026-12-31T21:46:42 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2026-12-31T21:46:41 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2026-12-31T21:35:28 | 172.235.41.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T21:34:38 | 45.33.12.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T21:05:10 | 43.106.81.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T20:54:14 | 77.239.112.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T20:42:41 | 45.79.149.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T20:35:38 | 146.190.255.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2026-12-31T20:35:38 | 146.190.255.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T20:20:19 | 101.42.50.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2026-12-31T20:20:18 | 101.42.50.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2026-12-31T19:58:26 | 172.232.108.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T19:43:58 | 45.148.10.0/24 | `GET` | `/.env` | Secret hunting |
| 2026-12-31T19:42:26 | 66.228.53.0/24 | `GET` | `/` | Home page visit |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 208 |
| Other scan (T1595) | 153 |
| Home page visit (T1595) | 110 |
| CMS or admin probe (T1595.003) | 56 |
| Self-identified scanner (T1595) | 55 |
| Product fingerprinting (T1595.002) | 40 |
| TLS on the HTTP port (T1595) | 31 |
| Other protocol probe (T1595) | 30 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Open proxy check (T1090) | 2 |
| Path traversal (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 131 |
| `/favicon.ico` | 20 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 18 |
| `/api/v1/version` | 8 |
| `/.env` | 7 |
| `/@vite/client` | 6 |
| `????` | 6 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/robots.txt` | 3 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/graphql` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 408 |
| `-` | 89 |
| `Mozilla/5.0` | 39 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 30 |
| `Mozilla/5.0 zgrab/0.x` | 23 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 6 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 5 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 4 |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:71.0) Gecko/20100101 Firefox/71.0` | 4 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 134.122.66.0/24 | 36 |
| 172.236.228.0/24 | 11 |
| 47.242.74.0/24 | 10 |
| 216.180.246.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 45.194.92.0/24 | 6 |
| 172.104.11.0/24 | 6 |
| 65.49.1.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 634 |
| 2026-12-30 | 72 |

