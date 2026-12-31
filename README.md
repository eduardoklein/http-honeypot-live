Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 130. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 1. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T06:47:11 | 104.28.215.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T06:38:46 | 172.235.41.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T06:36:21 | 45.33.14.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T06:26:44 | 66.228.43.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-31T06:26:44 | 66.228.43.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T06:26:44 | 66.228.43.0/24 | `` | `??????????????-?????v?????1}?O????i<?H????? ???jMG3??????????S????\??????_???>??` | Non-HTTP probe |
| 2026-12-31T05:41:21 | 204.76.203.0/24 | `CONNECT` | `icanhazip.com:443` | Other scan |
| 2026-12-31T05:41:21 | 204.76.203.0/24 | `CONNECT` | `api.ipinfo.io:443` | Other scan |
| 2026-12-31T05:40:20 | 216.180.246.0/24 | `GET` | `/+CSCOE+/logon.html` | Other scan |
| 2026-12-31T05:40:16 | 216.180.246.0/24 | `GET` | `/index.html` | Other scan |
| 2026-12-31T05:40:13 | 216.180.246.0/24 | `GET` | `/admin/index.html` | CMS or admin probe |
| 2026-12-31T05:40:10 | 216.180.246.0/24 | `GET` | `/manage/account/login` | Other scan |
| 2026-12-31T05:40:09 | 216.180.246.0/24 | `GET` | `/login` | Other scan |
| 2026-12-31T05:40:04 | 216.180.246.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T05:39:10 | 40.124.178.0/24 | `GET` | `/developmentserver/metadatauploader` | Other scan |
| 2026-12-31T05:38:07 | 216.180.246.0/24 | `` | `?????????????c??Y.?#A???Q?QH?????,4??]???,? ]S????kU6h]??c??^eMG??!?u?????i,?&??` | Non-HTTP probe |
| 2026-12-31T05:37:49 | 172.236.228.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T05:37:37 | 45.33.109.0/24 | `` | `stats` | Non-HTTP probe |
| 2026-12-31T05:37:27 | 216.180.246.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T05:36:20 | 216.180.246.0/24 | `GET` | `/` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 87 |
| Non-HTTP probe (T1595) | 19 |
| CMS or admin probe (T1595.003) | 13 |
| MCP server probe (T1595.003) | 8 |
| Command injection (T1190) | 2 |
| Secret hunting (T1552.001) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 58 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 11 |
| `/favicon.ico` | 9 |
| `/api/v1/version` | 4 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/api/mcp` | 2 |
| `/mcp/` | 2 |
| `/mcp` | 2 |
| `/sse` | 2 |
| `/robots.txt` | 2 |
| `/graphql` | 2 |
| `/@vite/client` | 2 |
| `????` | 2 |
| `????????????????????h????K??L????T5l??b??oB ?%?sSrV?Pv?j???????sd?=ud???E?%??&??` | 1 |
| `???+&??????Cookie: mstshash=zgrab` | 1 |

## Top user agents

| User agent | Requests |
|---|---|
| `-` | 25 |
| `Mozilla/5.0` | 19 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 15 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 14 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 13 |
| `Mozilla/5.0 zgrab/0.x` | 10 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 3 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 2 |
| `Mozilla/5.0 (compatible; kx360/1.0)` | 2 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, lik` | 2 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/14` | 2 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 2 |
| `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:134.0) Gecko/20100101 Firefox/134.0` | 2 |

## Top source networks

| Network | Requests |
|---|---|
| 216.180.246.0/24 | 9 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 65.49.1.0/24 | 6 |
| 172.236.228.0/24 | 5 |
| 45.194.92.0/24 | 3 |
| 120.48.101.0/24 | 3 |
| 172.104.11.0/24 | 3 |
| 209.38.81.0/24 | 3 |
| 89.117.49.0/24 | 3 |
| 66.228.43.0/24 | 3 |
| 181.225.102.0/24 | 2 |
| 198.235.24.0/24 | 2 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-30 | 72 |
| 2026-12-31 | 58 |

