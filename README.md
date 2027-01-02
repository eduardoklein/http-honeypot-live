Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1350. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 6. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-02T07:00:21 | 180.149.125.0/24 | `GET` | `/c/` | Other scan |
| 2027-01-02T06:57:57 | 172.104.11.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T06:52:12 | 66.132.195.0/24 | `GET` | `/app-ads.txt` | Self-identified scanner |
| 2027-01-02T06:52:11 | 66.132.195.0/24 | `` | `????????????4???]Z??,{???[?????????M;?????? >H ?E???? ???8????q???{???<Vv????&??` | TLS on the HTTP port |
| 2027-01-02T06:52:03 | 66.132.195.0/24 | `GET` | `/favicon.ico` | Self-identified scanner |
| 2027-01-02T06:52:02 | 66.132.195.0/24 | `` | `PRI * HTTP/2.0` | Other protocol probe |
| 2027-01-02T06:52:02 | 66.132.195.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T06:52:01 | 66.132.195.0/24 | `` | `???????????S???? ????(Y?k?` | TLS on the HTTP port |
| 2027-01-02T06:47:27 | 138.197.47.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-02T06:47:26 | 138.197.47.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T06:36:39 | 45.56.79.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T06:28:11 | 172.239.71.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/security.txt` | Other scan |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/.well-known/robots.txt` | Other scan |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/favicon` | Other scan |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/robots.txt` | Home page visit |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/.well-known/security.txt` | Other scan |
| 2027-01-02T06:17:02 | 208.68.39.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-02T06:17:01 | 208.68.39.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T06:16:44 | 66.132.224.0/24 | `GET` | `/phpinfo` | Self-identified scanner |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 249 |
| Home page visit (T1595) | 246 |
| Secret hunting (T1552.001) | 231 |
| Path traversal (T1190) | 115 |
| CMS or admin probe (T1595.003) | 107 |
| Self-identified scanner (T1595) | 105 |
| Product fingerprinting (T1595.002) | 89 |
| TLS on the HTTP port (T1595) | 71 |
| Command injection (T1190) | 68 |
| Other protocol probe (T1595) | 41 |
| MCP server probe (T1595.003) | 16 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 5 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 278 |
| `/favicon.ico` | 50 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 15 |
| `/.env` | 13 |
| `/@vite/client` | 12 |
| `????` | 10 |
| `PRI * HTTP/2.0` | 9 |
| `/admin/config.php` | 8 |
| `/robots.txt` | 7 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 7 |
| `/api/jolokia/version` | 6 |
| `/login` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/api/mcp` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 566 |
| `-` | 159 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 80 |
| `Mozilla/5.0` | 62 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 61 |
| `Mozilla/5.0 zgrab/0.x` | 38 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like ` | 35 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gec` | 35 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_4_1 like Mac OS X) AppleWebKit/605.1.15 (K` | 35 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 31 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:125.0) Gecko/20100101 Firefox/125.0` | 26 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 19 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 16 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 14 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 383 |
| 102.220.163.0/24 | 168 |
| 98.170.135.0/24 | 95 |
| 185.242.3.0/24 | 77 |
| 134.122.66.0/24 | 36 |
| 172.236.228.0/24 | 17 |
| 216.180.246.0/24 | 16 |
| 66.132.195.0/24 | 14 |
| 190.2.145.0/24 | 13 |
| 172.104.11.0/24 | 12 |
| 2.26.172.0/24 | 10 |
| 47.242.74.0/24 | 10 |
| 199.165.159.0/24 | 10 |
| 3.129.187.0/24 | 9 |
| 45.194.92.0/24 | 9 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 370 |
| 2027-01-02 | 256 |
| 2026-12-30 | 72 |

