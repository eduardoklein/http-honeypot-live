Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 45. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 0. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-30T20:50:41 | 85.217.140.0/24 | `` | `???????????b?????fBS?BU?5????'T??4??????f?? ??l?L?#???e+4?????p?5??0?~?s?@???&??` | Other scan |
| 2026-12-30T20:49:22 | 104.248.229.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T20:47:18 | 85.217.149.0/24 | `GET` | `/favicon.ico` | Other scan |
| 2026-12-30T20:47:18 | 85.217.149.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T20:34:56 | 45.194.92.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T20:32:12 | 103.170.40.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T20:16:51 | 103.170.40.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T20:15:08 | 205.210.31.0/24 | `` | `???????????XSc???????:??R???.?Q??=\????d^?P??h?????/?+?0?,?????'?#?????(?$???` | Other scan |
| 2026-12-30T20:15:08 | 205.210.31.0/24 | `` | `??????????????o??????C?9\?1?.??M$d*??-????; 7}_??d?d?` | Other scan |
| 2026-12-30T20:11:12 | 3.111.4.0/24 | `POST` | `/graphql` | Other scan |
| 2026-12-30T20:11:11 | 3.111.4.0/24 | `POST` | `/graphql` | Other scan |
| 2026-12-30T19:57:36 | 103.170.40.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T19:49:12 | 2.26.172.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T19:49:12 | 2.26.172.0/24 | `GET` | `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | Other scan |
| 2026-12-30T19:36:13 | 3.129.187.0/24 | `` | `????????????????=???M1?x}?6X???x???.????d?Z ?aVX??????c"????????<??P?"C\?-?A?&??` | Other scan |
| 2026-12-30T19:36:00 | 3.129.187.0/24 | `` | `???+&??????Cookie: mstshash=zgrab` | Other scan |
| 2026-12-30T19:34:09 | 3.129.187.0/24 | `` | `????????????????????h????K??L????T5l??b??oB ?%?sSrV?Pv?j???????sd?=ud???E?%??&??` | Other scan |
| 2026-12-30T19:31:45 | 3.129.187.0/24 | `GET` | `/robots.txt` | Other scan |
| 2026-12-30T19:31:40 | 3.129.187.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T19:31:36 | 3.129.187.0/24 | `GET` | `/` | Other scan |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| Other scan (T1595) | 38 |
| CMS or admin probe (T1595.003) | 6 |
| Command injection (T1190) | 1 |

## Top paths

| Path | Requests |
|---|---|
| `/` | 17 |
| `/boaform/adminformLogout//boaform/admin/login.asp` | 6 |
| `/favicon.ico` | 3 |
| `/api/mcp` | 2 |
| `/mcp/` | 2 |
| `/mcp` | 2 |
| `/sse` | 2 |
| `/graphql` | 2 |
| `/cgi-bin/luci/;stok=/locale?form=country` | 1 |
| `/robots.txt` | 1 |
| `????????????????????h????K??L????T5l??b??oB ?%?sSrV?Pv?j???????sd?=ud???E?%??&??` | 1 |
| `???+&??????Cookie: mstshash=zgrab` | 1 |
| `????????????????=???M1?x}?6X???x???.????d?Z ?aVX??????c"????????<??P?"C\?-?A?&??` | 1 |
| `/Bin/ScreenConnect.ClientSetup.msi?e=Access&y=Guest` | 1 |
| `??????????????o??????C?9\?1?.??M$d*??-????; 7}_??d?d?` | 1 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0 (compatible; Infrawatch/1.0; +https://infrawat.ch/)` | 15 |
| `Mozilla/5.0` | 7 |
| `-` | 7 |
| `visionheight.com/scan Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/126` | 3 |
| `Mozilla/5.0 zgrab/0.x` | 2 |
| `Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/126` | 2 |
| `Mozilla/5.0 (compatible; kx360/1.0)` | 2 |
| `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/14` | 2 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 1 |
| `Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chro` | 1 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 13_1) AppleWebKit/537.36 (KHTML, like Gec` | 1 |
| `Mozilla/5.0 (Linux; Android 7.0; Redmi Note 4) AppleWebKit/537.36 (KHTML, like G` | 1 |
| `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, lik` | 1 |

## Top source networks

| Network | Requests |
|---|---|
| 64.205.72.0/24 | 7 |
| 2.57.17.0/24 | 7 |
| 3.129.187.0/24 | 6 |
| 103.170.40.0/24 | 4 |
| 181.225.102.0/24 | 2 |
| 2.26.172.0/24 | 2 |
| 3.111.4.0/24 | 2 |
| 205.210.31.0/24 | 2 |
| 85.217.149.0/24 | 2 |
| 198.235.24.0/24 | 1 |
| 45.87.43.0/24 | 1 |
| 73.131.79.0/24 | 1 |
| 118.71.250.0/24 | 1 |
| 172.236.228.0/24 | 1 |
| 69.5.169.0/24 | 1 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-30 | 45 |

