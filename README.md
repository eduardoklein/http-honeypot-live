Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1399. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 6. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-02T12:50:43 | 177.71.58.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2027-01-02T12:36:30 | 172.236.119.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T12:36:03 | 45.33.12.0/24 | `` | `???&!??????Cookie: mstshash=` | RDP probe |
| 2027-01-02T12:22:17 | 168.144.71.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-02T12:22:16 | 168.144.71.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T12:20:39 | 177.71.58.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2027-01-02T12:01:11 | 165.22.47.0/24 | `GET` | `/aab8` | Self-identified scanner |
| 2027-01-02T12:01:10 | 165.22.47.0/24 | `GET` | `/aaa9` | Self-identified scanner |
| 2027-01-02T11:38:26 | 172.104.11.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T11:35:55 | 3.74.234.0/24 | `POST` | `/client/login` | Product fingerprinting |
| 2027-01-02T11:33:54 | 80.19.129.0/24 | `GET` | `/nms_probe_319868.aspx` | Other scan |
| 2027-01-02T11:33:54 | 80.19.129.0/24 | `POST` | `/` | Home page visit |
| 2027-01-02T11:03:42 | 187.127.249.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2027-01-02T11:03:42 | 187.127.249.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2027-01-02T10:57:42 | 216.180.246.0/24 | `GET` | `/admin/index.html` | CMS or admin probe |
| 2027-01-02T10:57:38 | 216.180.246.0/24 | `GET` | `/manage/account/login` | Product fingerprinting |
| 2027-01-02T10:57:33 | 216.180.246.0/24 | `GET` | `/login` | Product fingerprinting |
| 2027-01-02T10:57:25 | 216.180.246.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T10:53:22 | 216.180.246.0/24 | `` | `???????????_????W"????<?F????9??g-??JI??aP? ?"tq\f;?0)j+Vn??????????` | TLS on the HTTP port |
| 2027-01-02T10:51:28 | 216.180.246.0/24 | `GET` | `/` | Self-identified scanner |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Home page visit (T1595) | 265 |
| Other scan (T1595) | 254 |
| Secret hunting (T1552.001) | 231 |
| Path traversal (T1190) | 115 |
| Self-identified scanner (T1595) | 113 |
| CMS or admin probe (T1595.003) | 112 |
| Product fingerprinting (T1595.002) | 96 |
| TLS on the HTTP port (T1595) | 74 |
| Command injection (T1190) | 69 |
| Other protocol probe (T1595) | 41 |
| MCP server probe (T1595.003) | 16 |
| RDP probe (T1595) | 7 |
| Open proxy check (T1090) | 5 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 302 |
| `/favicon.ico` | 51 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 26 |
| `/api/v1/version` | 17 |
| `/@vite/client` | 14 |
| `/.env` | 13 |
| `????` | 10 |
| `PRI * HTTP/2.0` | 9 |
| `/admin/config.php` | 9 |
| `/robots.txt` | 7 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 7 |
| `/login` | 6 |
| `/api/jolokia/version` | 6 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/api/mcp` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 566 |
| `-` | 167 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 80 |
| `Mozilla/5.0` | 72 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 68 |
| `Mozilla/5.0 zgrab/0.x` | 42 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like ` | 35 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gec` | 35 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_4_1 like Mac OS X) AppleWebKit/605.1.15 (K` | 35 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 31 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:125.0) Gecko/20100101 Firefox/125.0` | 26 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 20 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 19 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 18 |
| `xfa1` | 15 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 383 |
| 102.220.163.0/24 | 168 |
| 98.170.135.0/24 | 95 |
| 185.242.3.0/24 | 77 |
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 23 |
| 172.236.228.0/24 | 18 |
| 172.104.11.0/24 | 14 |
| 190.2.145.0/24 | 14 |
| 66.132.195.0/24 | 14 |
| 2.26.172.0/24 | 10 |
| 45.194.92.0/24 | 10 |
| 47.242.74.0/24 | 10 |
| 199.165.159.0/24 | 10 |
| 3.129.187.0/24 | 9 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 370 |
| 2027-01-02 | 305 |
| 2026-12-30 | 72 |

