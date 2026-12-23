# Grid Strategy by QUANTKIT

[English](README.md) · 简体中文

<details>
<summary><strong>目录</strong></summary>

- [功能特点](#功能特点)
- [支持的交易所与推荐码](#支持的交易所与推荐码)
- [快速部署](#快速部署)
- [首次启动交易](#首次启动交易)
- [日常操作](#日常操作)
- [数据与安全](#数据与安全)
- [详细指南](#详细指南)
- [风险与许可](#风险与许可)
- [更新记录](CHANGELOG.md)

</details>

Grid Strategy by QUANTKIT 是一款免费的网格交易软件。通过 Docker 部署后，你可以在浏览器中管理多个交易所、账户和市场。

**目前支持 [Aftermath.Perpetuals](https://aftermath.finance/perpetuals/BTC-USDC) 和 [Lighter（Robinhood Chain）](https://robinhoodchain.lighter.xyz) 两家交易所。**

**交易必须使用已绑定[指定推荐码](#支持的交易所与推荐码)的账户。若账户未绑定指定推荐码，系统将在初始化时拒绝该账户交易并退出交易进程。**

Docker Hub 发布的 1.0.0 镜像（Linux AMD64、ARM64）已经过 Codex 静态安全审查。[查看审查报告](docs/security/1.0.0.zh-CN.md)

![中文总览，展示三个模拟市场的持仓、挂单和盈亏](docs/images/zh-CN/overview.png)

> 截图中的账户、行情、盈亏和日志均为模拟数据。示例参数仅用于展示界面。

## 功能特点

| 功能 | 说明 |
| --- | --- |
| 多账户、多市场 | 在多个交易所同时运行网格策略 |
| 网格模式 | 支持做多、做空和自动模式 |
| 趋势判断 | 根据趋势评分暂停或恢复开仓 |
| 稀疏开仓 | 逐步拉大开仓间距，减缓逆势加仓 |
| 运行中调整参数 | 可修改网格间距、单笔开仓数量等参数 |
| 交易监控 | 查看挂单、持仓和盈亏 |
| 消息通知 | 通过 Slack 接收运行汇总和交易进程退出提醒 |

## 支持的交易所与推荐码

**Lighter 仅支持 Robinhood Chain，请使用该链上的账户和 API 密钥。**

| 交易所 | 推荐码 | 使用指南 |
| --- | --- | --- |
| Lighter（Robinhood Chain） | `22269LUW` | [账户配置](docs/zh-CN/lighter.md) |
| Aftermath | `everyone` | [账户配置](docs/zh-CN/aftermath.md) |

交易手续费、资金费用及链上 Gas 等费用由用户承担。

## 快速部署

| 操作系统 | 运行环境 |
| --- | --- |
| Linux | 安装 Docker，打开终端 |
| Windows | [配置 Docker Desktop 和 WSL 2](docs/zh-CN/installation.md#windows-环境准备)，打开 WSL 的 Linux 终端 |

请在同一个终端中依次执行以下命令。

### 1. 创建运行目录

配置、账户和交易数据保存在主机的 `~/quantkit-grid/runtime/`。

```sh
mkdir -p ~/quantkit-grid
cd ~/quantkit-grid
mkdir -p -m 700 runtime
```

### 2. 拉取镜像

从 [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags) 拉取 1.0.0 镜像。Docker 自动选择 Linux AMD64 或 ARM64 版本。

```sh
IMAGE=quantkit/grid_strategy_by_quantkit:1.0.0
docker pull "$IMAGE"
```

### 3. 启动容器

```sh
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p 127.0.0.1:8080:8080 \
  --stop-timeout 60 \
  "$IMAGE"
```

如果 8080 端口已被占用，请按[端口冲突说明](docs/zh-CN/faq.md#web-访问与端口冲突)更换端口。

### 4. 打开管理界面

- **本机部署**：直接打开 [http://127.0.0.1:8080](http://127.0.0.1:8080)。
- **远程部署**：在本机执行以下命令，将 `user@server` 换成服务器的 SSH 用户名和地址。保持终端打开，再访问[本机地址](http://127.0.0.1:8080)。

```sh
ssh -N -L 8080:127.0.0.1:8080 user@server
```

如已更换端口，参见[本机访问与 SSH 隧道](docs/zh-CN/installation.md#本机访问与-ssh-隧道)。

## 首次启动交易

添加账户的详细步骤请参阅下方对应交易所的账户配置指南，市场配置和交易启停的操作说明与动图演示见[网格策略使用指南](docs/zh-CN/grid-strategy.md)。

```mermaid
flowchart LR
    A["添加账户"] --> B["配置市场"] --> C["启动交易进程"]
```

[Lighter 账户配置](docs/zh-CN/lighter.md) · [Aftermath 账户配置](docs/zh-CN/aftermath.md) · [配置市场](docs/zh-CN/grid-strategy.md#配置市场) · [启动交易](docs/zh-CN/grid-strategy.md#启动暂停与停止交易)

> **启动交易进程后，处于运行状态的市场可能立即提交真实订单。** 请先[核对账户、挂单和交易参数](docs/zh-CN/grid-strategy.md#启动暂停与停止交易)。

## 日常操作

交易期间请保持主机开机、网络畅通和容器运行。关闭浏览器不影响交易。

| 操作 | 方法 |
| --- | --- |
| 修改网格参数 | 市场管理 → 保存草稿 → [应用配置](docs/zh-CN/grid-strategy.md#应用配置) |
| 仅停止交易 | 总览 → **停止交易进程** |
| 停止容器 | `docker stop quantkit-grid` |
| 启动容器 | `docker start quantkit-grid`，再从总览手动启动交易 |
| 查看容器日志 | `docker logs --tail 100 quantkit-grid` |
| 升级版本 | [升级与回滚](docs/zh-CN/installation.md#版本升级与回滚) |

> **停止交易不会自动平仓。** 正常停机时，系统会尝试撤销开仓挂单，保留平仓挂单。请到交易所[核对挂单和持仓](docs/zh-CN/grid-strategy.md#彻底退出策略)。

## 数据与安全

- **管理界面**：请勿将管理端口直接暴露到公网。
- **账户密钥**：签名密钥采用可逆混淆保存，请限制对 `runtime/` 及其备份的访问。
- **数据备份**：升级或迁移前，停止容器并[备份完整的运行目录](docs/zh-CN/installation.md#备份与迁移)。

## 详细指南

| 指南 | 内容 |
| --- | --- |
| [安装与升级](docs/zh-CN/installation.md) | 环境准备、部署、备份、迁移与升级 |
| [Lighter（Robinhood Chain）](docs/zh-CN/lighter.md) | 账户及 API 密钥配置 |
| [Aftermath](docs/zh-CN/aftermath.md) | 账户及签名密钥配置 |
| [网格策略](docs/zh-CN/grid-strategy.md) | 策略原理、参数配置与交易操作 |
| [系统与日志](docs/zh-CN/system.md) | 网络代理、消息通知、显示设置与日志 |
| [常见问题](docs/zh-CN/faq.md) | 常见错误与解决方法 |

## 风险与许可

**本策略采用固定价格区间的等差网格，没有自动止损或退出机制。** 单边行情可能导致仓位持续累积、亏损扩大，甚至触发强制平仓。

[免责声明](DISCLAIMER.md) · [软件许可条款](LICENSE)
