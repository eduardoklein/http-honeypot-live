Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 963. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T19:45:47 | 172.104.11.0/24 | `` | `????` | TLS on the HTTP port |
| 2027-01-01T19:45:47 | 172.104.11.0/24 | `` | `????` | TLS on the HTTP port |
| 2027-01-01T19:44:54 | 172.104.11.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T19:42:40 | 45.79.5.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T19:30:03 | 143.110.236.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T19:30:03 | 143.110.236.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T19:29:00 | 3.129.187.0/24 | `` | `????????????O????Q{???+?????t???3??dE???6?? ?=?V???+c5T??hsl??U????c` | TLS on the HTTP port |
| 2027-01-01T19:27:56 | 3.129.187.0/24 | `` | `?????????????p?????? ?iw$?u??:?"?@?:c????$I ????????+?+????r?P4?????.1?W???U?&??` | TLS on the HTTP port |
| 2027-01-01T19:27:32 | 66.240.205.0/24 | `` | `145.ll?'?'?SGFjS2VkX0Q0OTkwNjI3?'?'?WIN-JNAPIER0859?'?'?JNapier?'?'?19-02-01?'?'` | Other protocol probe |
| 2027-01-01T19:25:26 | 3.129.187.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T19:19:41 | 172.105.128.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T19:06:25 | 85.217.149.0/24 | `GET` | `/favicon.ico` | Self-identified scanner |
| 2027-01-01T19:06:25 | 85.217.149.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T18:51:27 | 77.239.124.0/24 | `GET` | `/tmui/login.jsp` | Other scan |
| 2027-01-01T18:47:58 | 205.210.31.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T18:36:00 | 89.248.172.0/24 | `` | `????o???k??RH??#?:N????/??T???y?h?????="??? ??,??n?Y?bhl?(=':???o????????????(?` | TLS on the HTTP port |
| 2027-01-01T17:41:13 | 198.74.56.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T17:41:04 | 45.79.207.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T16:38:00 | 66.228.40.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T16:36:19 | 198.235.24.0/24 | `GET` | `/` | Self-identified scanner |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 210 |
| Home page visit (T1595) | 186 |
| Other scan (T1595) | 166 |
| Self-identified scanner (T1595) | 83 |
| CMS or admin probe (T1595.003) | 73 |
| Command injection (T1190) | 68 |
| Product fingerprinting (T1595.002) | 62 |
| TLS on the HTTP port (T1595) | 56 |
| Other protocol probe (T1595) | 34 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 4 |
| Path traversal (T1190) | 2 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 217 |
| `/favicon.ico` | 37 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 11 |
| `/@vite/client` | 10 |
| `????` | 8 |
| `/.env` | 8 |
| `/admin/config.php` | 7 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 6 |
| `PRI * HTTP/2.0` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/robots.txt` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 419 |
| `-` | 128 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0` | 54 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 51 |
| `Mozilla/5.0 zgrab/0.x` | 32 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 12 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 12 |
| `Go-http-client/1.1` | 11 |
| `xfa1` | 11 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 10 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |

## Top source networks

| Network | Requests |
|---|---|
| 130.12.182.0/24 | 382 |
| 185.242.3.0/24 | 77 |
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 16 |
| 172.236.228.0/24 | 14 |
| 172.104.11.0/24 | 10 |
| 47.242.74.0/24 | 10 |
| 190.2.145.0/24 | 10 |
| 3.129.187.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 2.26.172.0/24 | 8 |
| 106.75.65.0/24 | 8 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 239 |
| 2026-12-30 | 72 |

