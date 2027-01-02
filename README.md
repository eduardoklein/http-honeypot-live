Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1306. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 5. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-02T05:02:16 | 34.47.230.0/24 | `GET` | `/api/v1/version` | Product fingerprinting |
| 2027-01-02T05:02:15 | 34.47.230.0/24 | `GET` | `/@vite/client` | Product fingerprinting |
| 2027-01-02T05:02:13 | 130.12.182.0/24 | `GET` | `/.env` | Secret hunting |
| 2027-01-02T04:56:12 | 20.163.35.0/24 | `GET` | `/manager/text/list` | Self-identified scanner |
| 2027-01-02T04:31:20 | 54.71.208.0/24 | `OPTIONS` | `/` | Home page visit |
| 2027-01-02T04:24:10 | 196.188.28.0/24 | `GET` | `/nms_probe_674660.aspx` | Other scan |
| 2027-01-02T04:24:09 | 196.188.28.0/24 | `POST` | `/` | Home page visit |
| 2027-01-02T03:49:07 | 2.26.172.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Product fingerprinting |
| 2027-01-02T03:49:07 | 2.26.172.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T03:47:27 | 20.106.51.0/24 | `GET` | `/actuator/health` | Product fingerprinting |
| 2027-01-02T03:46:14 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2027-01-02T03:46:12 | 172.236.228.0/24 | `` | `????` | TLS on the HTTP port |
| 2027-01-02T03:42:46 | 45.194.92.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T03:41:34 | 172.235.41.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T03:41:07 | 45.79.207.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T03:40:57 | 102.220.163.0/24 | `GET` | `/%2eenv%2einfluxdb?v=WgNLU` | Secret hunting |
| 2027-01-02T03:35:05 | 100.55.73.0/24 | `GET` | `/` | Home page visit |
| 2027-01-02T03:27:27 | 77.67.26.0/24 | `GET` | `/sse` | MCP server probe |
| 2027-01-02T03:27:27 | 77.67.26.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-02T03:27:27 | 77.67.26.0/24 | `GET` | `/api/mcp` | MCP server probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 243 |
| Secret hunting (T1552.001) | 230 |
| Home page visit (T1595) | 229 |
| Path traversal (T1190) | 115 |
| CMS or admin probe (T1595.003) | 107 |
| Self-identified scanner (T1595) | 97 |
| Product fingerprinting (T1595.002) | 86 |
| Command injection (T1190) | 68 |
| TLS on the HTTP port (T1595) | 65 |
| Other protocol probe (T1595) | 38 |
| MCP server probe (T1595.003) | 16 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 5 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 261 |
| `/favicon.ico` | 45 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 14 |
| `/@vite/client` | 12 |
| `/.env` | 12 |
| `????` | 10 |
| `/admin/config.php` | 8 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 7 |
| `/robots.txt` | 6 |
| `PRI * HTTP/2.0` | 6 |
| `/api/jolokia/version` | 6 |
| `/login` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/api/mcp` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 557 |
| `-` | 150 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0` | 59 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 59 |
| `Mozilla/5.0 zgrab/0.x` | 36 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like ` | 35 |
| `Mozilla/5.0 (Linux; Android 14; Pixel 8 Pro) AppleWebKit/537.36 (KHTML, like Gec` | 35 |
| `Mozilla/5.0 (iPhone; CPU iPhone OS 17_4_1 like Mac OS X) AppleWebKit/605.1.15 (K` | 35 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 31 |
| `Mozilla/5.0 (X11; Linux x86_64; rv:125.0) Gecko/20100101 Firefox/125.0` | 26 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 14 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 14 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `Go-http-client/1.1` | 14 |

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
| 190.2.145.0/24 | 13 |
| 172.104.11.0/24 | 11 |
| 2.26.172.0/24 | 10 |
| 47.242.74.0/24 | 10 |
| 3.129.187.0/24 | 9 |
| 45.194.92.0/24 | 9 |
| 149.245.192.0/24 | 9 |
| 106.75.65.0/24 | 8 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 370 |
| 2027-01-02 | 212 |
| 2026-12-30 | 72 |

