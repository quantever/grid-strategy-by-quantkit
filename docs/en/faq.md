# Frequently asked questions

[Home](../../README.md) · [Grid strategy](grid-strategy.md) · [System & logs](system.md) · [FAQ](faq.md)

[Before you start](#before-you-start) · [Installation](#installation-and-access) · [Accounts](#accounts-and-network) · [Trading](#trading) · [Restarting](#restarting) · [Slack](#missing-slack-notifications) · [Support](#sharing-logs)

## Before you start

| Question | Answer |
| --- | --- |
| Is it free? | Yes. Link each account to the [required referral code](../../README.md#exchanges-and-referral-codes). You pay exchange fees and gas |
| Do the screenshots show paper trading? | The screenshots use simulated data. Starting the strategy with an exchange account can place real orders |
| Can I run multiple markets? | Yes, across multiple accounts. Use only one grid per account and market |
| Where are keys stored? | On the host in `runtime/private/accounts.json`. Keys are recoverable. Protect the [runtime directory and backups](installation.md#runtime-files-and-logs) |
| Must my computer stay on? | The Docker host must stay online and awake. For a remote deployment, you can shut down your local computer |
| What if the host sleeps, loses power or Docker Desktop exits? | Trading may stop while orders on the exchange can still fill. Check process status, fills, orders and positions before [resuming](grid-strategy.md#restore-or-start-fresh) |
| Can I open the dashboard on a phone? | The default address allows local access only. Keep the port off the public internet |
| How do I stop using the software? | [Exit the strategy](grid-strategy.md#exit-the-strategy), then [uninstall](installation.md#uninstall) |

## Installation and access

### Container startup

**Why won't the container start?** Check the status and recent logs.

```sh
docker ps -a
docker logs --tail 100 quantkit-grid
```

| Symptom | Action |
| --- | --- |
| Permission denied connecting to Docker | In your normal user terminal, prefix only the Docker commands with `sudo` |
| Cannot write to `/data` | Check disk space, ownership and write access to `runtime/` and its contents, especially after migration. Avoid granting everyone access |
| Image or compatible platform not found | Compare `uname -m` with the version and platforms on [Docker Hub](https://hub.docker.com/r/quantkit/grid_strategy_by_quantkit/tags) |
| Container exited or unavailable | Resolve the first startup error, then run `docker start quantkit-grid`. Recreate the container if you need to change its creation parameters |

### Web access and port conflicts

**What if port 8080 is busy?**

- For a new installation, [use port 8081](installation.md#install-and-start). If a failed start left a container with the same name, confirm it is stopped before running `docker rm quantkit-grid`.
- For an existing deployment, [stop and back up](installation.md#backups) first. Remove the stopped container and recreate it with the same image and runtime directory but the new port.
- If only the local SSH tunnel port is busy, change [the first port and browser URL](installation.md#local-access-and-ssh-tunnels).

**Why can't I open the dashboard?**

Check [container status](#container-startup) and the host port. For remote access, keep the [SSH tunnel](installation.md#local-access-and-ssh-tunnels) open.

**Does closing the page stop trading?**

No. Closing the browser or SSH tunnel leaves trading running. Use the [trading controls](grid-strategy.md#start-pause-and-stop-trading).

## Accounts and network

### Account and referral checks

**Why does startup fail after saving an account or linking a code?**

Startup checks permissions and referral status. In **System & logs → Startup output**, identify the exchange and account.

- For a referral mismatch, follow the [Lighter](lighter.md) or [Aftermath](aftermath.md) guide. For an agent wallet, check the main wallet.
- For timeouts, connection failures or exchange API errors, check connectivity first. A failed lookup does not establish referral status.
- Check every participating account on that exchange. One failed check can affect its other markets.

### Market sync

**Why can't I sync markets?**

1. If the control is disabled, stop trading in Overview, select the exchange under Markets and sync. Reopen **Add market** afterward.
2. For timeouts, check connectivity from both host and container. Check [proxy settings](system.md#network). Inside the container, `127.0.0.1` points to the container itself.

**Why does startup contact Binance when Trend is off?**

If indicator market data is missing, the software tries to fetch Binance spot and USDⓈ-M futures listings. Restore connectivity, stop trading and choose **Markets → Sync indicator markets**. Start trading once sync succeeds.

## Trading

| Question | Answer |
| --- | --- |
| Does crossing a bound trigger a stop-loss? | No. The bounds stay fixed and open positions can continue losing value |
| Does the position limit trigger automatic reduction? | No. It restricts new entries in that direction. Working orders can still fill and exceed the limit |
| Can I trade manually or change orders? | Avoid intervening on that account and market while running or paused. A confirmed position mismatch stops the market |
| Why did orders fill after stopping? | Exit orders remain open and some cancellations may fail. [Check orders and positions](grid-strategy.md#orders-and-positions-after-shutdown) |

### Startup failure

**Why won't the trading process start?** Read the first error in [Startup output](system.md#view-logs). Check [accounts and referrals](#account-and-referral-checks) or [connectivity](#market-sync) as indicated.

### No entry orders

**Why are there no entry orders while running?** Find the correct account and market in [Overview](grid-strategy.md#monitor-a-grid), then review the [settings](grid-strategy.md#settings-reference).

| Check | Possible cause |
| --- | --- |
| Process and market | Only the container is running, or the market is paused or stopped |
| Last sample | Data is stale. Check orders and positions on the exchange first |
| Price and spacing | Price is out of range or no level meets the minimum entry distance |
| Position limit | The account has reached the limit in this direction |
| One-time position | A position task may still be in progress |
| Trend | The score has not reached the start threshold or has triggered a pause |
| Growth cooldown | Rapid position growth has temporarily restricted entries |
| Price protection | Initial sampling is incomplete or the midpoint is too far from the median |

If orders are still missing, look for submission failures in [Trading logs](system.md#view-logs).

### Unexpected stop

Check whether the entire process exited or a single market stopped. Check the [logs](system.md#view-logs) at that time. For `position mismatch`, follow the steps below.

### Position mismatch

Check for manual trades, another bot or fills from old orders on the same account and market.

1. Check positions, fills and open orders on the exchange. Stop other bots on that market, confirm the old grid has stopped and cancel leftover orders.
2. The original grid cannot resume after a confirmed mismatch. [Start a new grid](grid-strategy.md#restore-or-start-fresh). To take over holdings, verify quantity and cost basis.
3. To stop trading permanently, [exit the strategy](grid-strategy.md#exit-the-strategy).

### Why can't I restore a grid?

Use the original `runtime/` and select [Restore grid history](grid-strategy.md#restore-or-start-fresh). If a position mismatch stopped the grid, check exchange records before proceeding.

## Restarting

**Why doesn't trading resume automatically?**

`docker start quantkit-grid` starts only the dashboard. In **Overview**, check accounts, markets, recovery settings and exchange positions, then click **Start trading process**.

- **Settings missing** — Avoid adding accounts or starting trading. Check that the container uses the original host directory and `runtime/`.
- **Interrupted position task** — Check actual positions, working orders and task settings to avoid building the position twice.

### Clear local data

For upgrades, restarts or [log cleanup](installation.md#runtime-files-and-logs), keep the runtime directory.

To start with empty settings:

1. Check open orders and positions, then [stop and back up](installation.md#backups).
2. Verify the backup and move the original `runtime/` to a protected location.
3. In the deployment directory, run `mkdir -m 700 runtime` followed by `docker start quantkit-grid`.
4. Verify the new directory before deciding whether to remove old data permanently.

Clearing local data removes local account settings and grid history. Exchange orders, positions and authorizations remain. Revoke unused credentials on the exchange when you stop using the software.

## Missing Slack notifications

[Saving notification settings](system.md#check-delivery) sends no test message. If an expected notification is missing:

1. Check the complete webhook URL, **Enable plugin notifications**, saved settings and destination channel.
2. For grid messages, confirm that trading has started and check [Trading logs](system.md#view-logs).
3. For exit alerts, select both options and check **Web activity** for delivery errors. Power outages, network failures or simultaneous dashboard shutdown can prevent delivery.

## Sharing logs

[Locate the error](system.md#view-logs) before preparing a report.

| Action | Details |
| --- | --- |
| Include | Version, CPU architecture, exchange, time and time zone, steps, error code and a few surrounding log lines |
| Redact | Account IDs, wallet addresses, order IDs, signatures, tokens, Slack webhooks and proxy credentials |
| Never send | Private keys, account files, databases or full backups |
