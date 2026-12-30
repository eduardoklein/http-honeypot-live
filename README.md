Live data from [http-honeypot](https://github.com/eduardoklein/http-honeypot), updated every hour.
Source addresses are cut to their network. Request bodies and headers are not listed.

# Honeypot report

Requests: 4. Unreadable lines: 0.

## Bait chain

Networks that requested `/.env`: 0. Networks that sent the bait password: 0 (none).

## Latest requests

| Time (UTC) | Network | Method | Path | Category |
|---|---|---|---|---|
| 2026-12-30T17:54:56 | 181.225.102.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |
| 2026-12-30T17:51:04 | 45.87.43.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T17:01:07 | 198.235.24.0/24 | `GET` | `/` | Other scan |
| 2026-12-30T16:48:53 | 181.225.102.0/24 | `GET` | `/boaform/adminformLogout//boaform/admin/login.asp` | CMS or admin probe |

## Attack categories

| Category (ATT&CK) | Requests |
|---|---|
| CMS or admin probe (T1595.003) | 2 |
| Other scan (T1595) | 2 |

## Top paths

| Path | Requests |
|---|---|
| `/boaform/adminformLogout//boaform/admin/login.asp` | 2 |
| `/` | 2 |

## Top user agents

| User agent | Requests |
|---|---|
| `Mozilla/5.0` | 3 |
| `Hello from Palo Alto Networks, find out more about our scans in https://docs-cor` | 1 |

## Top source networks

| Network | Requests |
|---|---|
| 181.225.102.0/24 | 2 |
| 198.235.24.0/24 | 1 |
| 45.87.43.0/24 | 1 |

## Requests per day

| Day | Requests |
|---|---|
| 2026-12-30 | 4 |

