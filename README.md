Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 193. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 1. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-31T08:01:28 | 159.223.35.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-31T08:01:28 | 46.101.160.0/24 | `` | `????????????+O???D?b?Q??5<?DF](;?\?pt,!??Zl ?*????b?????Y?????,????R3???s????&?+` | Non-HTTP probe |
| 2026-12-31T08:01:27 | 46.101.160.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T08:01:27 | 167.71.43.0/24 | `` | `??????????????UR???76?????%Ik?c?????'?????? S?????d??UhY????????N?????k{iCf??&?+` | Non-HTTP probe |
| 2026-12-31T08:01:27 | 201.79.82.0/24 | `GET` | `/solr/admin/cores?action=STATUS&wt=json` | CMS or admin probe |
| 2026-12-31T08:01:27 | 201.79.91.0/24 | `` | `????$??? ??_?v1???Ro?.??????Z?Z&???????A??? 3?,M??????b????R?a??Yx?????p6UrQ?>??` | Non-HTTP probe |
| 2026-12-31T08:01:27 | 201.79.81.0/24 | `GET` | `/cgi-bin/authLogin.cgi` | Other scan |
| 2026-12-31T08:01:27 | 139.59.211.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T08:01:27 | 201.79.82.0/24 | `GET` | `/solr/admin/info/system` | CMS or admin probe |
| 2026-12-31T08:01:27 | 167.71.43.0/24 | `GET` | `/v2/_catalog` | Other scan |
| 2026-12-31T08:01:27 | 167.71.43.0/24 | `` | `???????????????9????b???y?+???a??xz??5W]?M? 3?Zc?7?l?}?p???@?U??????T???+\???&?+` | Non-HTTP probe |
| 2026-12-31T08:01:27 | 134.122.66.0/24 | `` | `???(2F??????????????????????????????????????` | Non-HTTP probe |
| 2026-12-31T08:01:25 | 134.122.66.0/24 | `GET` | `/` | Other scan |
| 2026-12-31T08:01:25 | 134.122.66.0/24 | `GET` | `/HNAP1` | Other scan |
| 2026-12-31T08:01:25 | 134.122.66.0/24 | `GET` | `/evox/about` | Other scan |
| 2026-12-31T08:01:24 | 134.122.66.0/24 | `GET` | `/odinhttpcall1798704084` | Other scan |
| 2026-12-31T08:01:24 | 134.122.66.0/24 | `POST` | `/sdk` | Other scan |
| 2026-12-31T08:01:24 | 134.122.66.0/24 | `` | `????i???e??U???random1random2random3random4????/?` | Non-HTTP probe |
| 2026-12-31T08:01:24 | 134.122.66.0/24 | `` | `t3 12.1.2` | Non-HTTP probe |
| 2026-12-31T08:01:24 | 134.122.66.0/24 | `` | `GIOP????$???????????????????abcdef??????get?????` | Non-HTTP probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 109 |
| Non-HTTP probe (T1595) | 53 |
| CMS or admin probe (T1595.003) | 16 |
| MCP server probe (T1595.003) | 12 |
| Command injection (T1190) | 2 |
| Secret hunting (T1552.001) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 70 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 12 |
| `/favicon.ico` | 12 |
| `/api/v1/version` | 4 |
| `/api/mcp` | 3 |
| `/mcp/` | 3 |
| `/mcp` | 3 |
| `/sse` | 3 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 2 |
| `/robots.txt` | 2 |
| `/graphql` | 2 |
| `/@vite/client` | 2 |
| `????` | 2 |
| `????i???e??U???random1random2random3random4????/?` | 2 |
| `????????????????????h????K??L????T5l??b??oB ?%?sSrV?Pv?j???????sd?=ud???E?%??&??` | 1 |

## Top user agents

| User agent | Requests |
|---|---|
| `-` | 63 |
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 22 |
| `Mozilla/5.0` | 20 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 15 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)` | 13 |
| `Mozilla/5.0 zgrab/0.x` | 12 |
| `Mozilla/5.0 (compatible; GenomeCrawlerd/1.0; +https://www.nokia.com/genomecrawle` | 8 |
| `Go-http-client/1.1` | 6 |
| `Mozilla/5.0 (compatible; Odin; https://docs.getodin.com/)` | 5 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/15` | 4 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 3 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 2 |
| `Mozilla/5.0 (compatible; kx360/1.0)` | 2 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, lik` | 2 |

## Top source networks

| Network | Requests |
|---|---|
| 134.122.66.0/24 | 36 |
| 216.180.246.0/24 | 9 |
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 103.170.40.0/24 | 7 |
| 193.176.31.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 65.49.1.0/24 | 6 |
| 172.236.228.0/24 | 5 |
| 45.194.92.0/24 | 3 |
| 120.48.101.0/24 | 3 |
| 172.104.11.0/24 | 3 |
| 209.38.81.0/24 | 3 |
| 89.117.49.0/24 | 3 |
| 66.228.43.0/24 | 3 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-31 | 121 |
| 2026-12-30 | 72 |

