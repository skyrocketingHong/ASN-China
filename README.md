<p align="center">English · <a href="README_ZH.md">简体中文</a></p>

<h1 align="center">ASN-China</h1>

<p align="center">
  Daily-updated plain-text routing rule lists for China and US ASNs and China IPv4/IPv6 CIDR prefixes.
</p>

<p align="center">
  <a href="https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml"><img src="https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml/badge.svg?branch=main" alt="Update workflow status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

ASN-China provides five plain-text routing lists ready for Mihomo and compatible proxy clients. GitHub Actions pulls upstream BGP and CIDR data every day and commits updates to this repository.

## Rule Files

Download any list directly or point a remote rule provider at its raw URL:

| File | Contents | Raw URL |
| --- | --- | --- |
| [`ASN.China.list`](ASN.China.list) | China ASN rules (`IP-ASN,<number>`) | [Raw](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/ASN.China.list) |
| [`ASN.US.list`](ASN.US.list) | US ASN rules (`IP-ASN,<number>`) | [Raw](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/ASN.US.list) |
| [`IP.China.list`](IP.China.list) | China IPv4 and IPv6 CIDRs | [Raw](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IP.China.list) |
| [`IPv4.China.list`](IPv4.China.list) | China IPv4 CIDRs | [Raw](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IPv4.China.list) |
| [`IPv6.China.list`](IPv6.China.list) | China IPv6 CIDRs | [Raw](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IPv6.China.list) |

## Quick Start (Mihomo)

Add these entries to your `rule-providers` and `rules` sections, before the catch-all `MATCH` rule, to send matching China ASN and IP traffic to `DIRECT`:

```yaml
rule-providers:
  cnasn:
    type: http
    behavior: classical
    format: text
    path: ./rules/cnasn.list
    url: https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/ASN.China.list
    interval: 86400
  cnip:
    type: http
    behavior: ipcidr
    format: text
    path: ./rules/cnip.list
    url: https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IP.China.list
    interval: 86400
rules:
  - RULE-SET,cnasn,DIRECT
  - RULE-SET,cnip,DIRECT
```

When switching to another file, keep `format: text`, use `behavior: classical` for ASN lists, and use `behavior: ipcidr` for CIDR lists. `interval: 86400` checks for updates every 24 hours. See the [Mihomo rule-provider documentation](https://wiki.metacubex.one/en/config/rule-providers/) for additional options.

## Data Sources and Schedule

- **ASN lists**: `scripts/ASN_CN.py` and `scripts/ASN_US.py` extract ASN entries from the Hurricane Electric BGP Toolkit pages for [China](https://bgp.he.net/country/CN) and the [United States](https://bgp.he.net/country/US).
- **IP CIDR lists**: `scripts/IP_CN.py` syncs the combined, IPv4, and IPv6 China prefix lists from [cbuijs/ipasn](https://github.com/cbuijs/ipasn).
- **Automated updates**: The [Update workflow](https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml) runs on a daily schedule at 00:00 CST (UTC+8, `16:00 UTC`), as well as on pushes and manual triggers, and commits any changes back to `main`.

## Local Generation

Requires Python 3.13 (matching the workflow). Run from the repository root to fetch upstream data and overwrite all five list files:

```bash
python -m pip install requests lxml
python scripts/IP_CN.py
python scripts/ASN_CN.py
python scripts/ASN_US.py
```

## Project Structure

| Path | Description |
| --- | --- |
| `ASN.China.list`, `ASN.US.list` | Generated China and US ASN rule lists |
| `IP.China.list`, `IPv4.China.list`, `IPv6.China.list` | Synced China IPv4/IPv6 CIDR lists |
| `scripts/` | Python scripts that fetch upstream data and write the five list files |
| `.github/workflows/ci.yml` | Scheduled daily update and auto-commit workflow |

## Sources and License

Originally created by [Vincent Young](https://github.com/missuo) in [missuo/ASN-China](https://github.com/missuo/ASN-China). The upstream repository also notes the author's ASN ([AS206729](https://bgp.he.net/AS206729)) and its [historical rename commit](https://github.com/missuo/ASN-China/commit/4345acd8e146c99d56792977d88ed1d6417c9e22).

Licensed under the [MIT License](LICENSE).

## AI-Assisted Development

This project was developed with assistance from generative AI.

[![Vibe PR](https://raw.githubusercontent.com/fenxer/llm-things/main/stickers/vibe-pr.svg)](https://github.com/fenxer/llm-things/blob/main/stickers/vibe-pr.svg)
