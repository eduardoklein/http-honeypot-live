Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 1065. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 3. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2027-01-01T21:00:21 | 185.242.226.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T20:46:03 | 172.239.71.0/24 | `GET` | `/` | Home page visit |
| 2027-01-01T20:41:21 | 205.210.31.0/24 | `GET` | `/` | Self-identified scanner |
| 2027-01-01T20:38:40 | 45.79.168.0/24 | `` | `OPTIONS / RTSP/1.0` | Other protocol probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/royal-elementor-addons/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/everest-forms-pro/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-json/wp/v2/pages?search=ht_form&_fields=link` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/wpbookit/README.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/drag-and-drop-multiple-file-upload-contact-form-7/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/fusion-builder/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/custom-css-js-php/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/elex-helpdesk-customer-support-ticket-system/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/learning-management-system/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/locateandfilter/README.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/local-sync/README.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/wedevs-project-manager/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/wp-libre-form/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/intelligent-importer/readme.txt` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-json/masteriyo/v1` | CMS or admin probe |
| 2027-01-01T20:31:46 | 98.170.135.0/24 | `GET` | `/wp-content/plugins/locateandfilter/readme.txt` | CMS or admin probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 213 |
| Secret hunting (T1552.001) | 210 |
| Home page visit (T1595) | 198 |
| CMS or admin probe (T1595.003) | 94 |
| Self-identified scanner (T1595) | 85 |
| Product fingerprinting (T1595.002) | 81 |
| Command injection (T1190) | 68 |
| TLS on the HTTP port (T1595) | 56 |
| Other protocol probe (T1595) | 35 |
| MCP server probe (T1595.003) | 12 |
| RDP probe (T1595) | 6 |
| Open proxy check (T1090) | 4 |
| Path traversal (T1190) | 2 |
| Login attempt (T1110) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 230 |
| `/favicon.ico` | 37 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 24 |
| `/api/v1/version` | 12 |
| `/@vite/client` | 11 |
| `????` | 8 |
| `/.env` | 8 |
| `/admin/config.php` | 7 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 6 |
| `/api/jolokia/version` | 6 |
| `PRI * HTTP/2.0` | 5 |
| `/login` | 5 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 4 |
| `/robots.txt` | 4 |
| `/api/json?tree=mode` | 4 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 509 |
| `-` | 135 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/12` | 79 |
| `Mozilla/5.0` | 54 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 52 |
| `Mozilla/5.0 zgrab/0.x` | 32 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 23 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 14 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 12 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 12 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 12 |
| `Go-http-client/1.1` | 11 |
| `xfa1` | 11 |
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

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 652 |
| 2027-01-01 | 341 |
| 2026-12-30 | 72 |

