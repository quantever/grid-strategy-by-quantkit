# Grid Strategy by QUANTKIT

English · [简体中文](README.zh-CN.md)

<details>
<summary><strong>Contents</strong></summary>

- [Features](#features)
- [Exchanges and referral codes](#exchanges-and-referral-codes)
- [Quick start](#quick-start)
- [Start trading](#start-trading)
- [Everyday tasks](#everyday-tasks)
- [Data and security](#data-and-security)
- [Guides](#guides)
- [Risk and license](#risk-and-license)
- [Changelog](CHANGELOG.md)

</details>

Grid Strategy by QUANTKIT is free grid trading software. Run it in Docker and manage multiple exchanges, accounts and markets from your browser.

**Supported exchanges are [Aftermath Perpetuals](https://aftermath.finance/perpetuals/BTC-USDC) and [Lighter (Robinhood Chain only)](https://robinhoodchain.lighter.xyz).**

**Each trading account must be linked to the [required referral code](#exchanges-and-referral-codes). If an account lacks the required code, the software rejects it during initialization and the trading process exits.**

Codex performed a static security review of the Linux AMD64 and ARM64 images published on Docker Hub for version 1.0.0. [Read the report](docs/security/1.0.0.en.md)

![Overview showing positions, open orders and P&L for three sample markets](docs/images/en/overview.png)

> Screenshots use simulated accounts, prices, P&L and logs. Settings are examples only.

## Features

| Feature | What you can do |
| --- | --- |
| Multiple accounts and markets | Run grids on several exchanges at once |
| Grid modes | Choose Long, Short or Auto |
| Trend | Pause and resume entries based on a trend score |
| Sparse entries | Increase the distance between entries to slow position growth when prices move against you |
| Live configuration | Adjust grid spacing and order size while trading |
| Monitoring | Track open orders, positions and P&L |
| Slack | Receive hourly summaries and trading process exit alerts |

## Exchanges and referral codes

**Lighter is supported only on Robinhood Chain. Use an account and API key for that chain.**

| Exchange | Referral code | Guide |
| --- | --- | --- |
| Lighter (Robinhood Chain) | `22269LUW` | [Set up an account](docs/en/lighter.md) |
| Aftermath | `everyone` | [Set up an account](docs/en/aftermath.md) |

You pay trading fees, funding charges and blockchain gas fees.

## Quick start

| OS | Preparation |
| --- | --- |
| Linux | Install Docker and open a terminal |
| Windows | [Set up Docker Desktop and WSL 2](docs/en/installation.md#windows), then open your Linux terminal in WSL |

Run the commands below in order in the same terminal.

### 1. Create the runtime directory

Settings, accounts and trading data live in `~/quantkit-grid/runtime/` on the host.

```sh
mkdir -p ~/quantkit-grid
cd ~/quantkit-grid
mkdir -p -m 700 runtime
```

### 2. Pull the image

Pull version 1.0.0 from [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags). Docker selects Linux AMD64 or ARM64 automatically.

```sh
IMAGE=quantkit/grid_strategy_by_quantkit:1.0.0
docker pull "$IMAGE"
```

### 3. Start the container

```sh
docker run -d --name quantkit-grid \
  --user "$(id -u):$(id -g)" \
  --tmpfs "/run/quantkit:mode=0700,uid=$(id -u),gid=$(id -g)" \
  --mount "type=bind,src=$PWD/runtime,dst=/data" \
  -p 127.0.0.1:8080:8080 \
  --stop-timeout 60 \
  "$IMAGE"
```

If port 8080 is in use, [choose another host port](docs/en/faq.md#web-access-and-port-conflicts).

### 4. Open the dashboard

- **Local host** — Open [http://127.0.0.1:8080](http://127.0.0.1:8080).
- **Remote server** — Run the following on your computer, replacing `user@server` with your SSH username and server address. Keep the terminal open and visit [the local URL](http://127.0.0.1:8080).

```sh
ssh -N -L 8080:127.0.0.1:8080 user@server
```

If you changed the port, see [Local access and SSH tunnels](docs/en/installation.md#local-access-and-ssh-tunnels).

## Start trading

Follow the account guide for your exchange. The [grid strategy guide](docs/en/grid-strategy.md) includes animated walkthroughs of market setup and trading controls.

```mermaid
flowchart LR
    A["Add an account"] --> B["Configure a market"] --> C["Start the trading process"]
```

[Lighter](docs/en/lighter.md) · [Aftermath](docs/en/aftermath.md) · [Configure a market](docs/en/grid-strategy.md#configure-a-market) · [Start trading](docs/en/grid-strategy.md#start-pause-and-stop-trading)

> **Markets set to Run may place real orders immediately on startup.** First [check your account, open orders and settings](docs/en/grid-strategy.md#start-pause-and-stop-trading).

## Everyday tasks

Keep the host online and the container running. You can close the browser without interrupting trading.

| Task | Action |
| --- | --- |
| Edit a grid | Markets → Save draft → [Apply configuration](docs/en/grid-strategy.md#apply-configuration) |
| Stop trading only | Overview → **Stop trading process** |
| Stop the container | `docker stop quantkit-grid` |
| Start the container | `docker start quantkit-grid`, then start trading manually in Overview |
| Read container logs | `docker logs --tail 100 quantkit-grid` |
| Change versions | [Upgrade or roll back](docs/en/installation.md#upgrade) |

> **Stopping trading does not close positions.** A normal shutdown attempts to cancel entry orders and leaves closing orders open. [Check orders and positions on the exchange](docs/en/grid-strategy.md#exit-the-strategy).

## Data and security

- **Dashboard** — Keep the management port off the public internet.
- **Signing keys** — The software uses reversible obfuscation. Restrict access to `runtime/` and all backups.
- **Backups** — Before upgrading or migrating, stop the container and [back up the entire runtime directory](docs/en/installation.md#backups).

## Guides

| Guide | Topics |
| --- | --- |
| [Installation and upgrades](docs/en/installation.md) | Setup, backups, migration and upgrades |
| [Lighter (Robinhood Chain)](docs/en/lighter.md) | Account and API key setup |
| [Aftermath](docs/en/aftermath.md) | Account and signing wallet setup |
| [Grid strategy](docs/en/grid-strategy.md) | How grids work, settings and trading controls |
| [System & logs](docs/en/system.md) | Proxies, notifications, display settings and logs |
| [FAQ](docs/en/faq.md) | Common issues and troubleshooting |

## Risk and license

**The grid uses fixed price bounds and equal spacing. It has no automatic stop-loss or exit.** A sustained move in one direction can increase exposure and losses and may lead to liquidation.

[Disclaimer](DISCLAIMER.md) · [Software license](LICENSE)
