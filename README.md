Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1094. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 5. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T23:47:46 | 172.105.96.0/24 | `GET` | `/.git/HEAD` | Secret hunting |
| 2027-01-01T23:34:55 | 45.33.80.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T23:30:56 | 190.2.145.0/24 | `GET` | `/admin/assets/images/support.png` | CMS or admin probe |
| 2027-01-01T23:30:50 | 190.2.145.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T23:30:42 | 190.2.145.0/24 | `GET` | `/admin/config.php` | CMS or admin probe |
| 2027-01-01T23:22:27 | 168.197.128.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T22:54:02 | 47.92.246.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T22:54:02 | 47.92.246.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T22:38:02 | 170.64.224.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T22:38:01 | 170.64.224.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T22:37:45 | 170.64.224.0/24 | `GET` | `/robots.txt` | Home page visit |
| 2027-01-01T22:36:08 | 128.14.236.0/24 | `GET` | `/config.json` | Other scan |
| 2027-01-01T22:36:08 | 128.14.236.0/24 | `GET` | `/sitemap.xml` | Other scan |
| 2027-01-01T22:36:07 | 128.14.236.0/24 | `GET` | `/robots.txt` | Home page visit |
| 2027-01-01T22:36:07 | 128.14.236.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T22:36:06 | 128.14.236.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T22:35:55 | 128.14.236.0/24 | `` | `????????????-p1?c?{?TL???YB?D??U<???g???v?? uB??k??J?>???F???9?0???z?????????4??` | TLS on the HTTP port |
| 2027-01-01T22:33:30 | 172.236.119.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T22:27:12 | 3.210.104.0/24 | `POST` | `/` | Home page visit |
| 2027-01-01T22:27:11 | 3.210.104.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 216 |
| Home page visit (T1595) | 213 |
| Secret hunting (T1552.001) | 213 |
| CMS or admin probe (T1595.003) | 96 |
| Self-identified scanner (T1595) | 87 |
| Product fingerprinting (T1595.002) | 82 |
| Command injection (T1190) | 68 |
| TLS on the HTTP port (T1595) | 57 |
| Other protocol probe (T1595) | 36 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 5 |
| Path traversal (T1190) | 2 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 241 |
| `/favicon.ico` | 41 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 13 |
| `/@vite/client` | 11 |
| `/.env` | 10 |
| `????` | 8 |
| `/admin/config.php` | 8 |
| `/robots.txt` | 6 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 6 |
| `/api/jolokia/version` | 6 |
| `PRI * HTTP/2.0` | 5 |
| `/login` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/api/json?tree=mode` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 513 |
| `-` | 138 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0` | 57 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 55 |
| `Mozilla/5.0 zgrab/0.x` | 33 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `xfa1` | 14 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 12 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 12 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 12 |
| `Go-http-client/1.1` | 12 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 98.170.135.0/24 | 95 |
| 185.242.3.0/24 | 77 |
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 16 |
| 172.236.228.0/24 | 15 |
| 190.2.145.0/24 | 13 |
| 172.104.11.0/24 | 10 |
| 47.242.74.0/24 | 10 |
| 3.129.187.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 2.26.172.0/24 | 8 |
| 45.194.92.0/24 | 8 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 370 |
| 2026-12-30 | 72 |

