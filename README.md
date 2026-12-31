Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 683. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T17:51:32 | 20.14.94.0/24 | `GET` | `/hudson` | Self-identified scanner |
| 2026-12-31T17:40:41 | 172.104.11.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T17:37:51 | 45.238.26.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T17:37:10 | 151.245.151.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2026-12-31T17:37:10 | 151.245.151.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T17:19:59 | 72.60.57.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2026-12-31T17:19:59 | 72.60.57.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2026-12-31T17:06:30 | 172.236.127.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T16:52:59 | 160.202.241.0/24 | `GET` | `/nms_probe_667899.aspx` | Other scan |
| 2026-12-31T16:52:57 | 160.202.241.0/24 | `POST` | `/` | Home page visit |
| 2026-12-31T16:49:40 | 149.245.192.0/24 | `GET` | `/.env` | Secret hunting |
| 2026-12-31T16:48:26 | 149.245.192.0/24 | `GET` | `/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php` | Other scan |
| 2026-12-31T16:48:26 | 149.245.192.0/24 | `GET` | `/.env` | Secret hunting |
| 2026-12-31T16:48:26 | 149.245.192.0/24 | `POST` | `/` | Home page visit |
| 2026-12-31T16:39:20 | 45.33.109.0/24 | `` | `????MQTT???` | Other protocol probe |
| 2026-12-31T16:25:29 | 200.59.89.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-31T16:21:59 | 130.12.182.0/24 | `GET` | `/` | Home page visit |
| 2026-12-31T16:21:59 | 130.12.182.0/24 | `GET` | `/info/phpinfo` | Other scan |
| 2026-12-31T16:21:59 | 130.12.182.0/24 | `GET` | `/testphpinfo.php` | Other scan |
| 2026-12-31T16:21:58 | 130.12.182.0/24 | `GET` | `/testphpinfo` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 207 |
| Other scan (T1595) | 153 |
| Home page visit (T1595) | 95 |
| CMS or admin probe (T1595.003) | 56 |
| Self-identified scanner (T1595) | 54 |
| Product fingerprinting (T1595.002) | 37 |
| TLS on the HTTP port (T1595) | 29 |
| Other protocol probe (T1595) | 29 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Open proxy check (T1090) | 2 |
| Path traversal (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 118 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 18 |
| `/favicon.ico` | 18 |
| `/api/v1/version` | 7 |
| `/.env` | 6 |
| `/@vite/client` | 5 |
| `????` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/robots.txt` | 2 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 2 |
| `/graphql` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 405 |
| `-` | 86 |
| `Mozilla/5.0` | 35 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 25 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Mozilla/5.0 zgrab/0.x` | 22 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 5 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 4 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 4 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:71.0) Gecko/20100101 Firefox/71.0` | 3 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 134.122.66.0/24 | 36 |
| 47.242.74.0/24 | 10 |
| 172.236.228.0/24 | 9 |
| 216.180.246.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 172.104.11.0/24 | 6 |
| 65.49.1.0/24 | 6 |
| 167.94.146.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 611 |
| 2026-12-30 | 72 |

