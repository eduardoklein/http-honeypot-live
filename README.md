Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1280. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 5. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-02T02:47:05 | 102.220.163.0/24 | `GET` | `/%2e%2e/.env.influxdb?v=Pzk5X` | Path traversal |
| 2027-01-02T02:44:28 | 102.220.163.0/24 | `GET` | `/.env.ini?v=dLtWh` | Secret hunting |
| 2027-01-02T02:40:56 | 66.228.53.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T02:36:57 | 178.62.208.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-02T02:36:57 | 178.62.208.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T02:34:43 | 66.132.195.0/24 | `GET` | `/info.php` | Self-identified scanner |
| 2027-01-02T02:34:43 | 66.132.195.0/24 | `` | `?????????????'?U17]?FnoHD?????N??B?????` | TLS on the HTTP port |
| 2027-01-02T02:34:40 | 66.132.195.0/24 | `GET` | `/favicon.ico` | Self-identified scanner |
| 2027-01-02T02:34:40 | 66.132.195.0/24 | `` | `PRI * HTTP/2.0` | Other protocol probe |
| 2027-01-02T02:34:40 | 66.132.195.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T02:34:40 | 66.132.195.0/24 | `` | `????????????????` | TLS on the HTTP port |
| 2027-01-02T02:23:15 | 216.25.90.0/24 | `` | `??????????????TE???W.??C????dxf?J??z??E?$?]??h?????/?+?0?,?????'?#?????(?$???` | TLS on the HTTP port |
| 2027-01-02T02:23:15 | 216.25.90.0/24 | `` | `????????????C??????:????n?M??b?!?Ih???` | TLS on the HTTP port |
| 2027-01-02T02:13:27 | 102.220.163.0/24 | `GET` | `/%2e%2e/.env.jan?v=waIsd` | Path traversal |
| 2027-01-02T02:13:19 | 102.220.163.0/24 | `GET` | `/.env.jan%00?v=jHpcl` | Secret hunting |
| 2027-01-02T02:13:08 | 102.220.163.0/24 | `GET` | `/%2eenv%2ejan?v=L4XP7` | Secret hunting |
| 2027-01-02T02:12:35 | 102.220.163.0/24 | `GET` | `/%2e%2e/.env.invoice?v=ryTYH` | Path traversal |
| 2027-01-02T02:12:16 | 102.220.163.0/24 | `GET` | `/%2eenv%2einvoice?v=pQcbu` | Secret hunting |
| 2027-01-02T02:11:46 | 102.220.163.0/24 | `GET` | `/%2e%2e/.env.ini?v=nNFot` | Path traversal |
| 2027-01-02T01:53:04 | 216.25.89.0/24 | `GET` | `/` | Self-identified scanner |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 242 |
| Secret hunting (T1552.001) | 227 |
| Home page visit (T1595) | 223 |
| Path traversal (T1190) | 115 |
| CMS or admin probe (T1595.003) | 107 |
| Self-identified scanner (T1595) | 91 |
| Product fingerprinting (T1595.002) | 82 |
| Command injection (T1190) | 68 |
| TLS on the HTTP port (T1595) | 63 |
| Other protocol probe (T1595) | 38 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 5 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 251 |
| `/favicon.ico` | 44 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 13 |
| `/@vite/client` | 11 |
| `/.env` | 11 |
| `????` | 8 |
| `/admin/config.php` | 8 |
| `/robots.txt` | 6 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 6 |
| `PRI * HTTP/2.0` | 6 |
| `/api/jolokia/version` | 6 |
| `/login` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/api/json?tree=mode` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 556 |
| `-` | 146 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 58 |
| `Mozilla/5.0` | 57 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like ` | 35 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gec` | 34 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_4_1 like Mac OS X) AppleWebKit/605.1.15 (K` | 34 |
| `Mozilla/5.0 zgrab/0.x` | 33 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:125.0) Gecko/20100101 Firefox/125.0` | 26 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 14 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `xfa1` | 14 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 13 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 102.220.163.0/24 | 166 |
| 98.170.135.0/24 | 95 |
| 185.242.3.0/24 | 77 |
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 16 |
| 172.236.228.0/24 | 15 |
| 190.2.145.0/24 | 13 |
| 172.104.11.0/24 | 11 |
| 47.242.74.0/24 | 10 |
| 3.129.187.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 2.26.172.0/24 | 8 |
| 45.194.92.0/24 | 8 |
| 106.75.65.0/24 | 8 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 370 |
| 2027-01-02 | 186 |
| 2026-12-30 | 72 |

