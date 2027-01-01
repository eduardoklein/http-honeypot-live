Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 837. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T12:55:02 | 130.226.254.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T12:47:39 | 27.37.225.0/24 | `GET` | `/boaform/admin/formLogin?username=user&psd=user` | CMS or admin probe |
| 2027-01-01T12:41:52 | 172.236.228.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T12:36:47 | 77.239.124.0/24 | `GET` | `/login` | Product fingerprinting |
| 2027-01-01T12:34:21 | 45.79.207.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T12:14:30 | 216.180.246.0/24 | `GET` | `/admin/index.html` | CMS or admin probe |
| 2027-01-01T12:14:27 | 216.180.246.0/24 | `GET` | `/manage/account/login` | Product fingerprinting |
| 2027-01-01T12:14:21 | 216.180.246.0/24 | `GET` | `/login` | Product fingerprinting |
| 2027-01-01T12:14:17 | 216.180.246.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T12:11:59 | 130.226.254.0/24 | `` | `?????????????T?????XC??,~s??V^?8o??1E???L?K ?X?r?c?H??Jz???00\????D$?0?T?k?3?&??` | TLS on the HTTP port |
| 2027-01-01T12:10:59 | 216.180.246.0/24 | `` | `??????????????n?e??3???Cm9??V??M~)#W??????\ ???R???7??4???-???????x??? ??????&??` | TLS on the HTTP port |
| 2027-01-01T12:09:22 | 216.180.246.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T12:08:08 | 216.180.246.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T12:07:20 | 8.243.116.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T11:52:33 | 8.243.116.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T11:36:14 | 3.74.234.0/24 | `POST` | `/client/login` | Product fingerprinting |
| 2027-01-01T11:35:23 | 45.79.181.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T11:09:59 | 34.156.238.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T10:46:20 | 172.239.64.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T10:38:06 | 139.99.120.0/24 | `GET` | `/zzz` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 209 |
| Home page visit (T1595) | 162 |
| Other scan (T1595) | 156 |
| Self-identified scanner (T1595) | 75 |
| CMS or admin probe (T1595.003) | 72 |
| Product fingerprinting (T1595.002) | 55 |
| TLS on the HTTP port (T1595) | 48 |
| Other protocol probe (T1595) | 33 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 4 |
| Open proxy check (T1090) | 3 |
| Path traversal (T1190) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 190 |
| `/favicon.ico` | 30 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 10 |
| `/@vite/client` | 9 |
| `/.env` | 7 |
| `????` | 6 |
| `/admin/config.php` | 6 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 5 |
| `PRI * HTTP/2.0` | 5 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/robots.txt` | 3 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 416 |
| `-` | 115 |
| `Mozilla/5.0` | 52 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 44 |
| `Mozilla/5.0 zgrab/0.x` | 29 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `Go-http-client/1.1` | 11 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 10 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `xfa1` | 10 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 8 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 8 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:162.0) Gecko/20100101 Firefox/162.0` | 7 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 16 |
| 172.236.228.0/24 | 13 |
| 47.242.74.0/24 | 10 |
| 149.245.192.0/24 | 9 |
| 190.2.145.0/24 | 9 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 172.104.11.0/24 | 7 |
| 65.49.1.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 113 |
| 2026-12-30 | 72 |

