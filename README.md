Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 816. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T09:51:59 | 180.149.126.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T09:49:49 | 66.132.172.0/24 | `GET` | `/app-ads.txt` | Self-identified scanner |
| 2027-01-01T09:49:47 | 66.132.172.0/24 | `` | `?????????????!???????O????S?E?????h??v^c2?? ????4?a2??'>??!????N?>j)h????9???&??` | TLS on the HTTP port |
| 2027-01-01T09:49:35 | 66.132.172.0/24 | `GET` | `/favicon.ico` | Self-identified scanner |
| 2027-01-01T09:49:35 | 66.132.172.0/24 | `` | `PRI * HTTP/2.0` | Other protocol probe |
| 2027-01-01T09:48:57 | 66.132.172.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T09:47:09 | 66.132.195.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T09:47:04 | 66.132.195.0/24 | `` | `???????????]?:js.??pn??b???:???5m?????J_'=? i?e???i}? 2??v? 3UA???y??s?^???p?&??` | TLS on the HTTP port |
| 2027-01-01T09:34:43 | 45.33.90.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T09:34:15 | 68.183.84.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T09:34:14 | 68.183.84.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T09:34:13 | 205.210.31.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T09:32:11 | 134.209.156.0/24 | `GET` | `/favicon.ico` | Home page visit |
| 2027-01-01T09:32:10 | 134.209.156.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T09:17:43 | 50.116.49.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T09:11:04 | 65.49.1.0/24 | `` | `????{???w??J????????0n?1?mhI?"??l!??x"c-???????/?+???????????` | TLS on the HTTP port |
| 2027-01-01T09:09:22 | 66.132.159.0/24 | `GET` | `/phpinfo` | Self-identified scanner |
| 2027-01-01T09:09:22 | 66.132.159.0/24 | `` | `???????????n?e{_????H?*#xY??a????4?Z???8A?V ?{Ygx?+??\iD6Uh?????I????P???????&??` | TLS on the HTTP port |
| 2027-01-01T09:09:19 | 66.132.159.0/24 | `GET` | `/favicon.ico` | Self-identified scanner |
| 2027-01-01T09:09:19 | 66.132.159.0/24 | `` | `PRI * HTTP/2.0` | Other protocol probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Secret hunting (T1552.001) | 209 |
| Home page visit (T1595) | 156 |
| Other scan (T1595) | 155 |
| CMS or admin probe (T1595.003) | 70 |
| Self-identified scanner (T1595) | 70 |
| Product fingerprinting (T1595.002) | 50 |
| TLS on the HTTP port (T1595) | 46 |
| Other protocol probe (T1595) | 33 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Command injection (T1190) | 4 |
| Open proxy check (T1090) | 3 |
| Path traversal (T1190) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 179 |
| `/favicon.ico` | 30 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 10 |
| `/@vite/client` | 8 |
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
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 414 |
| `-` | 112 |
| `Mozilla/5.0` | 51 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 41 |
| `Mozilla/5.0 zgrab/0.x` | 28 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 10 |
| `Go-http-client/1.1` | 10 |
| `Mozilla/5.0 (compatible; CensysInspect/1.1; +https://about.censys.io/)` | 10 |
| `Mozilla/5.0 (compatible; AssetCollector/0.1)` | 10 |
| `xfa1` | 10 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 8 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 8 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:162.0) Gecko/20100101 Firefox/162.0` | 7 |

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
| 65.49.1.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 92 |
| 2026-12-30 | 72 |

