Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 724. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T23:57:43 | 205.210.31.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T23:49:29 | 92.101.121.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T23:49:10 | 2.26.172.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T23:49:10 | 2.26.172.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Product fingerprinting |
| 2026-12-31T23:37:31 | 207.189.11.0/24 | `` | `??????????????x6y????e?????T?7?Ze?` | TLS on the HTTP port |
| 2026-12-31T23:37:27 | 207.189.11.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest&c=Pin:2027&c=2027&c=&c=&c=&c` | Product fingerprinting |
| 2026-12-31T23:36:19 | 172.239.64.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T23:35:47 | 91.92.47.0/24 | `GET` | `/(X(A))/EddExS:%E2%80%9D,1)%E2%80%A8%23If%20P=0%E2%80%A8End%20Sub%E2%80%A8Shared` | Path traversal |
| 2026-12-31T23:35:37 | 45.79.115.0/24 | `` | `????u???q???vR$B??N?JE?h????????M?\?b????8?????/?+???????????` | TLS on the HTTP port |
| 2026-12-31T23:35:06 | 45.79.115.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T23:30:03 | 200.59.91.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T23:20:31 | 72.60.222.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2026-12-31T23:20:30 | 72.60.222.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2026-12-31T23:15:43 | 31.14.254.0/24 | `GET` | `/` | Self-identified scanner |
| 2026-12-31T23:14:29 | 200.59.91.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T23:11:12 | 190.2.145.0/24 | `GET` | `/admin/config.php` | CMS or admin probe |
| 2026-12-31T23:11:12 | 190.2.145.0/24 | `GET` | `/admin/config.php` | CMS or admin probe |
| 2026-12-31T23:10:29 | 200.59.91.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T22:54:55 | 173.249.37.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T22:54:54 | 173.249.37.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Product fingerprinting |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 208 |
| Other scan (T1595) | 153 |
| Home page visit (T1595) | 112 |
| CMS or admin probe (T1595.003) | 62 |
| Self-identified scanner (T1595) | 58 |
| Product fingerprinting (T1595.002) | 44 |
| TLS on the HTTP port (T1595) | 33 |
| Other protocol probe (T1595) | 30 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Open proxy check (T1090) | 2 |
| Path traversal (T1190) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 136 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 22 |
| `/favicon.ico` | 20 |
| `/api/v1/version` | 9 |
| `/@vite/client` | 7 |
| `/.env` | 7 |
| `????` | 6 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/robots.txt` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/graphql` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 408 |
| `-` | 91 |
| `Mozilla/5.0` | 46 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 31 |
| `Mozilla/5.0 zgrab/0.x` | 24 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 8 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 6 |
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
| 2.26.172.0/24 | 6 |
| 45.194.92.0/24 | 6 |
| 172.104.11.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2026-12-30 | 72 |

