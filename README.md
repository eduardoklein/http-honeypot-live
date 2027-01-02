Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1261. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 5. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-02T01:53:04 | 216.25.89.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T01:44:31 | 172.105.128.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T01:43:26 | 45.33.14.0/24 | `` | `*1` | Other protocol probe |
| 2027-01-02T01:21:28 | 102.220.163.0/24 | `GET` | `/%2f%2eaws%2fconfig?v=OMzIS` | Secret hunting |
| 2027-01-02T01:21:17 | 102.220.163.0/24 | `GET` | `/%2e%2e/wp-config%2ephp?v=RW3AG` | Path traversal |
| 2027-01-02T01:20:47 | 102.220.163.0/24 | `GET` | `/%2e%2e/.aws/credentials?v=Yiw9e` | Path traversal |
| 2027-01-02T01:20:42 | 102.220.163.0/24 | `GET` | `/%2e%2e/%2e%2e/%2e%2e/wp-config.php?v=rQASF` | Path traversal |
| 2027-01-02T01:20:31 | 102.220.163.0/24 | `GET` | `/%2e%2e/%2e%2e/wp-config%2ephp?v=Fywnd` | Path traversal |
| 2027-01-02T01:20:12 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fconfig.json` | Path traversal |
| 2027-01-02T01:20:11 | 102.220.163.0/24 | `GET` | `/%2e%2e/%2e%2e/wp-config.php?v=QCXib` | Path traversal |
| 2027-01-02T01:20:11 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2f.git/config` | Path traversal |
| 2027-01-02T01:20:11 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fweb.config` | Path traversal |
| 2027-01-02T01:20:05 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fconfig.php` | Path traversal |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/%252e%252e/%252e%252e/phpinfo.php` | Other scan |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/%252e%252e/%252e%252e/.aws/credentials` | Secret hunting |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fphpinfo.php` | Path traversal |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fproc/self/environ` | Path traversal |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fconfig/database.yml` | Path traversal |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2fwp-config.php` | Path traversal |
| 2027-01-02T01:20:04 | 102.220.163.0/24 | `GET` | `/....//%2f....//%2f.env.secrets` | Path traversal |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 242 |
| Secret hunting (T1552.001) | 223 |
| Home page visit (T1595) | 220 |
| Path traversal (T1190) | 111 |
| CMS or admin probe (T1595.003) | 107 |
| Self-identified scanner (T1595) | 88 |
| Product fingerprinting (T1595.002) | 82 |
| Command injection (T1190) | 68 |
| TLS on the HTTP port (T1595) | 59 |
| Other protocol probe (T1595) | 37 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 5 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 248 |
| `/favicon.ico` | 42 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 13 |
| `/@vite/client` | 11 |
| `/.env` | 11 |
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
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 552 |
| `-` | 141 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0` | 57 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 57 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like ` | 35 |
| `Mozilla/5.0 zgrab/0.x` | 33 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_4_1 like Mac OS X) AppleWebKit/605.1.15 (K` | 32 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gec` | 30 |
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
| 102.220.163.0/24 | 158 |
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
| 2027-01-02 | 167 |
| 2026-12-30 | 72 |

