Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 215. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 1. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T09:59:09 | 46.151.178.0/24 | `GET` | `/ews/exchange.asmx` | Other scan |
| 2026-12-31T09:59:09 | 46.151.178.0/24 | `GET` | `/autodiscover/autodiscover.xml` | Other scan |
| 2026-12-31T09:59:09 | 46.151.178.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:48:21 | 2.26.172.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:48:21 | 2.26.172.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Other scan |
| 2026-12-31T09:47:40 | 77.239.124.0/24 | `GET` | `/index.htm` | Other scan |
| 2026-12-31T09:40:48 | 147.182.230.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-31T09:40:48 | 147.182.230.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:35:22 | 45.33.80.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:34:06 | 45.33.14.0/24 | `` | `????u???q??o?` | Non-HTTP probe |
| 2026-12-31T09:33:29 | 45.33.14.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:14:01 | 167.94.146.0/24 | `GET` | `/info.php` | Other scan |
| 2026-12-31T09:14:00 | 167.94.146.0/24 | `` | `???????????Rk3[?Q???I,?@??0????B???????sr?? ????????d??????rA??t??B????!??!??&??` | Non-HTTP probe |
| 2026-12-31T09:13:57 | 167.94.146.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-31T09:13:57 | 167.94.146.0/24 | `` | `PRI * HTTP/2.0` | Non-HTTP probe |
| 2026-12-31T09:13:57 | 167.94.146.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T09:13:56 | 167.94.146.0/24 | `` | `???????????????&z???Zuh6??"??]??????H@????? ?d???$???????` | Non-HTTP probe |
| 2026-12-31T09:02:05 | 45.194.92.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T08:53:40 | 172.104.11.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T08:38:37 | 45.79.207.0/24 | `GET` | `/` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 126 |
| Non-HTTP probe (T1595) | 57 |
| CMS or admin probe (T1595.003) | 17 |
| MCP server probe (T1595.003) | 12 |
| Command injection (T1190) | 2 |
| Secret hunting (T1552.001) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 80 |
| `/favicon.ico` | 14 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 13 |
| `/api/v1/version` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/robots.txt` | 2 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 2 |
| `/graphql` | 2 |
| `/@vite/client` | 2 |
| `????` | 2 |
| `PRI * HTTP/2.0` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `-` | 67 |
| `Mozilla/5.0` | 22 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 17 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 15 |
| `Mozilla/5.0 zgrab/0.x` | 14 |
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
| 216.180.246.0/24 | 9 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 65.49.1.0/24 | 6 |
| 167.94.146.0/24 | 6 |
| 172.236.228.0/24 | 5 |
| 2.26.172.0/24 | 4 |
| 45.194.92.0/24 | 4 |
| 172.104.11.0/24 | 4 |
| 45.33.14.0/24 | 4 |
| 120.48.101.0/24 | 3 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 143 |
| 2026-12-30 | 72 |

