Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 794. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T08:58:06 | 5.252.165.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T08:58:06 | 5.252.165.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Product fingerprinting |
| 2027-01-01T08:37:40 | 165.101.231.0/24 | `????????????????????GET` | `/admin/config.php` | CMS or admin probe |
| 2027-01-01T08:35:19 | 194.195.210.0/24 | `` | `????u???q????nL$?pou?????KD???o?6&??m?" ?d#????/?+???????????` | TLS on the HTTP port |
| 2027-01-01T08:32:17 | 50.116.49.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T08:19:45 | 190.2.145.0/24 | `GET` | `/admin/config.php` | CMS or admin probe |
| 2027-01-01T07:48:27 | 172.105.128.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:45:59 | 196.202.38.0/24 | `POST` | `/GponForm/diag_Form?images/` | Other scan |
| 2027-01-01T07:42:38 | 67.207.87.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:37:19 | 72.14.178.0/24 | `` | `????u???q??????????^!?+???@n???cRe??b?U??i?????/?+???????????` | TLS on the HTTP port |
| 2027-01-01T07:30:34 | 220.202.112.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T07:30:34 | 59.52.102.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:27:32 | 118.212.122.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:27:30 | 101.71.221.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:04:41 | 172.105.128.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T07:04:36 | 4.150.188.0/24 | `GET` | `/developmentserver/metadatauploader` | Product fingerprinting |
| 2027-01-01T06:45:49 | 134.199.152.0/24 | `GET` | `/.git/config` | Secret hunting |
| 2027-01-01T06:16:56 | 45.79.181.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T06:06:58 | 54.227.96.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T05:27:00 | 199.165.159.0/24 | `` | `PRI * HTTP/2.0` | Other protocol probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 209 |
| Other scan (T1595) | 155 |
| Home page visit (T1595) | 149 |
| CMS or admin probe (T1595.003) | 70 |
| Self-identified scanner (T1595) | 62 |
| Product fingerprinting (T1595.002) | 50 |
| TLS on the HTTP port (T1595) | 41 |
| Other protocol probe (T1595) | 31 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 4 |
| Open proxy check (T1090) | 3 |
| Path traversal (T1190) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 170 |
| `/favicon.ico` | 26 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 10 |
| `/@vite/client` | 8 |
| `/.env` | 7 |
| `????` | 6 |
| `/admin/config.php` | 6 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 5 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/robots.txt` | 3 |
| `PRI * HTTP/2.0` | 3 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 414 |
| `-` | 105 |
| `Mozilla/5.0` | 51 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 39 |
| `Mozilla/5.0 zgrab/0.x` | 28 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 10 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `xfa1` | 10 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 7 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 6 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:162.0) Gecko/20100101 Firefox/162.0` | 5 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 134.122.66.0/24 | 36 |
| 172.236.228.0/24 | 12 |
| 47.242.74.0/24 | 10 |
| 216.180.246.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 190.2.145.0/24 | 9 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 172.104.11.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 2.26.172.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2026-12-30 | 72 |
| 2027-01-01 | 70 |

