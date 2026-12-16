<p align="center"><a href="README.md">English</a> · 简体中文</p>

<h1 align="center">ASN-China</h1>

<p align="center">
  每日自动更新的纯文本路由规则集，收录中国和美国的 ASN 以及中国 IPv4/IPv6 网段。
</p>

<p align="center">
  <a href="https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml"><img src="https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml/badge.svg?branch=main" alt="更新工作流状态"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT 许可证"></a>
</p>

ASN-China 提供五份纯文本路由规则清单，可直接用于 Mihomo 及兼容的代理客户端。GitHub Actions 每天拉取上游 BGP 和网段数据，并将更新提交到仓库。

## 规则文件

可直接下载清单，或将原始文件链接填入客户端的远程规则集配置：

| 文件 | 内容 | 原始链接 |
| --- | --- | --- |
| [`ASN.China.list`](ASN.China.list) | 中国 ASN 规则（`IP-ASN,<编号>`） | [原始文件](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/ASN.China.list) |
| [`ASN.US.list`](ASN.US.list) | 美国 ASN 规则（`IP-ASN,<编号>`） | [原始文件](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/ASN.US.list) |
| [`IP.China.list`](IP.China.list) | 中国 IPv4 和 IPv6 网段（CIDR） | [原始文件](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IP.China.list) |
| [`IPv4.China.list`](IPv4.China.list) | 中国 IPv4 网段（CIDR） | [原始文件](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IPv4.China.list) |
| [`IPv6.China.list`](IPv6.China.list) | 中国 IPv6 网段（CIDR） | [原始文件](https://raw.githubusercontent.com/skyrocketingHong/ASN-China/main/IPv6.China.list) |

## 快速开始（Mihomo）

将以下配置合并到已有的 `rule-providers` 和 `rules` 中，并放在兜底的 `MATCH` 规则之前，即可让命中中国 ASN 或 IP 网段的流量走直连（`DIRECT`）：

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

改用其他文件时，保持 `format: text` 不变；ASN 列表用 `behavior: classical`，CIDR 网段用 `behavior: ipcidr`。`interval: 86400` 表示每 24 小时检查一次更新。更多选项可查看 [Mihomo 规则集文档](https://wiki.metacubex.one/en/config/rule-providers/)。

## 数据来源与更新

- **ASN 清单**：`scripts/ASN_CN.py` 和 `scripts/ASN_US.py` 从 Hurricane Electric BGP Toolkit 的[中国](https://bgp.he.net/country/CN)与[美国](https://bgp.he.net/country/US)页面提取 ASN 并生成规则。
- **IP 网段清单**：`scripts/IP_CN.py` 从 [cbuijs/ipasn](https://github.com/cbuijs/ipasn) 同步中国的混合网段、IPv4 和 IPv6 三份清单。
- **定时更新**：[更新工作流](https://github.com/skyrocketingHong/ASN-China/actions/workflows/ci.yml)计划每天北京时间 00:00（UTC+8，即 UTC 16:00）运行，推送和手动触发时也会执行，并把变动自动提交到 `main`。

## 本地生成

需要与工作流一致的 Python 3.13 环境。在仓库根目录运行以下命令，会拉取上游数据并覆盖五份清单：

```bash
python -m pip install requests lxml
python scripts/IP_CN.py
python scripts/ASN_CN.py
python scripts/ASN_US.py
```

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `ASN.China.list`、`ASN.US.list` | 生成的中国和美国 ASN 规则清单 |
| `IP.China.list`、`IPv4.China.list`、`IPv6.China.list` | 同步的中国 IPv4/IPv6 CIDR 网段清单 |
| `scripts/` | 拉取上游数据并写入五份清单的 Python 脚本 |
| `.github/workflows/ci.yml` | 每日定时更新与自动提交工作流 |

## 来源与许可

原项目由 [Vincent Young](https://github.com/missuo) 创建，详见上游仓库 [missuo/ASN-China](https://github.com/missuo/ASN-China)。上游仓库也记录了作者的 ASN（[AS206729](https://bgp.he.net/AS206729)）和[历史更名提交](https://github.com/missuo/ASN-China/commit/4345acd8e146c99d56792977d88ed1d6417c9e22)。

项目遵循 [MIT 许可证](LICENSE)。

## AI 辅助开发

本项目在开发过程中使用生成式 AI 协助编码。

[![Vibe PR](https://raw.githubusercontent.com/fenxer/llm-things/main/stickers/vibe-pr.svg)](https://github.com/fenxer/llm-things/blob/main/stickers/vibe-pr.svg)
