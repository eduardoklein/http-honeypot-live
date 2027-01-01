Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 744. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T02:00:10 | 144.126.230.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T02:00:09 | 144.126.230.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:55:32 | 66.228.53.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:55:07 | 173.255.212.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T01:53:11 | 190.2.145.0/24 | `GET` | `/admin/assets/images/support.png` | CMS or admin probe |
| 2027-01-01T01:53:10 | 190.2.145.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:53:06 | 190.2.145.0/24 | `GET` | `/admin/config.php` | CMS or admin probe |
| 2027-01-01T01:28:44 | 183.204.62.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T01:28:43 | 183.204.62.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:28:06 | 47.254.44.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:28:06 | 47.254.44.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:27:43 | 47.254.44.0/24 | `` | `???????????I?????i?Y???e-?Ud]???b8?g??9dZ8f g??i???????N???g?p??<Z??T???8'O;?&?+` | TLS on the HTTP port |
| 2027-01-01T01:21:29 | 43.106.99.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T01:16:40 | 92.101.121.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2027-01-01T01:04:59 | 103.138.75.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T00:51:06 | 52.91.91.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T00:36:28 | 172.104.11.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T00:36:00 | 45.33.14.0/24 | `` | `????u???q???/,??a????????0=q2?F???rY???????????/?+???????????` | TLS on the HTTP port |
| 2027-01-01T00:18:23 | 185.242.226.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T00:14:04 | 181.208.138.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 208 |
| Other scan (T1595) | 153 |
| Home page visit (T1595) | 125 |
| CMS or admin probe (T1595.003) | 66 |
| Self-identified scanner (T1595) | 59 |
| Product fingerprinting (T1595.002) | 44 |
| TLS on the HTTP port (T1595) | 35 |
| Other protocol probe (T1595) | 30 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 2 |
| Open proxy check (T1090) | 2 |
| Path traversal (T1190) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 148 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/favicon.ico` | 22 |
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
| `/admin/config.php` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 410 |
| `-` | 93 |
| `Mozilla/5.0` | 49 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 33 |
| `Mozilla/5.0 zgrab/0.x` | 25 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 8 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 6 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 6 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `xfa1` | 5 |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:71.0) Gecko/20100101 Firefox/71.0` | 4 |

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
| 172.104.11.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 2.26.172.0/24 | 6 |
| 45.194.92.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2026-12-30 | 72 |
| 2027-01-01 | 20 |

