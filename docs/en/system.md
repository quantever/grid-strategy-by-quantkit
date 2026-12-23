# System & logs

[Home](../../README.md) · [Grid strategy](grid-strategy.md) · [System & logs](system.md) · [FAQ](faq.md)

[Network](#network) · [Notifications](#notifications) · [Display settings](#display-settings) · [View logs](#view-logs)

Open **System & logs** in the sidebar.

| Setting | Stop trading first? | How to check |
| --- | --- | --- |
| Network | Yes | Sync markets. The trading process uses the settings on its next start |
| Notifications | Yes | Check Slack after starting. Saving sends no test message |
| Language and time zone | No | Changes take effect immediately in this browser |

## Network

Select **Network → Configure network**, choose a connection type and click **Save configuration**.

| Proxy location | Connection type or example |
| --- | --- |
| No proxy needed | Select **Direct** |
| Docker Desktop host | Select **Use proxy**, e.g. `http://host.docker.internal:10808` |
| Another device on your LAN | For example, `http://192.168.1.10:10808` |

Use the actual address and port reachable from the container. Inside the container, `127.0.0.1` points to the container itself. The proxy must support HTTP CONNECT without a username or password.

[Sync markets](grid-strategy.md#sync-markets) · [Troubleshoot sync](faq.md#market-sync)

![Network settings with a sample proxy address](../images/en/network.png)

## Notifications

Slack summaries and exit alerts can include account names, positions and P&L. Choose a channel with restricted access.

### Get a Slack webhook URL

1. Open [Slack apps](https://api.slack.com/apps). Choose an app or click **Create New App** and select your workspace.
2. Open **Incoming Webhooks** and turn on **Activate Incoming Webhooks**.
3. Click **Add New Webhook to Workspace**, select a channel and click **Allow**.
4. Copy the channel's **Webhook URL**, starting with `https://hooks.slack.com/services/`. See [Slack's guide](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/).

**Keep the URL private.** Anyone with it can post to the channel. Hide the entire URL in screenshots.

### Choose notifications

Under **System & logs → Notifications**, paste the URL into **Slack Webhook URL**, choose the options below and click **Save notifications**.

| Option | Messages |
| --- | --- |
| Enable plugin notifications | Hourly grid summaries and alerts |
| Notify me when the trading process exits | Alerts in the same channel when the dashboard detects a normal or unexpected exit |

**Select both options for exit alerts.** The second option alone sends nothing. Select only the first for grid messages alone.

> A power outage, network failure or simultaneous shutdown of the dashboard can prevent delivery.

![Notification settings with an example webhook](../images/en/notifications.png)

### Alert types

| Notification | Trigger |
| --- | --- |
| Hourly summary | Open orders, positions and P&L for each market every hour |
| Price out of range | The price moves beyond the grid bounds |
| Position limit | The account position reaches its configured limit |
| [Position mismatch](faq.md#position-mismatch) | The strategy confirms a mismatch with the exchange and stops that market |
| Account interruption or recovery | Trading on an account becomes unavailable or resumes |
| Process exit | The dashboard detects an exit with both options enabled |

### Example summary

The sample shows each market's status, grid position, buy and sell order counts and P&L. Gross realized P&L is before fees.

![Simulated hourly Slack summary](../images/en/hourly-status.png)

### Check delivery

Saving does not send a test. After starting trading, look for the next hourly summary. If exit alerts are enabled, check the channel the next time you stop the trading process normally.

[No messages in Slack?](faq.md#missing-slack-notifications)

## Display settings

- **Language** — Choose English or Simplified Chinese in the top right.
- **Time zone** — In **Display settings**, search for a zone such as `Asia/Shanghai` or `UTC`. Select **Use browser time zone** to restore the default.

The setting immediately updates sample times and Web activity. The footer shows the selected zone. **Trading logs and Startup output use server time.** Preferences are local to this browser.

![Display settings and time zone selection](../images/en/settings.png)

## View logs

![Numbered trading logs, startup output and Web activity with simulated data](../images/en/logs.png)

| Issue | Where to look | What to check |
| --- | --- | --- |
| [Startup failure](faq.md#startup-failure) | ① Startup output | First error, exchange and account |
| [No entries](faq.md#no-entry-orders), failed orders or cancellations | ② Trading logs | Market, order error and exchange response |
| [Unexpected stop](faq.md#unexpected-stop) | ② Trading logs | Errors preceding the stop, especially `position mismatch` |
| Apply failed | On-screen message and ③ Web activity | Correct highlighted fields. For reload failures, check Trading logs |
| [Missing exit alert](faq.md#missing-slack-notifications) | ③ Web activity | Errors sending the exit notification |
| [Dashboard inaccessible](faq.md#web-access-and-port-conflicts) | Container logs | Run `docker logs --tail 100 quantkit-grid` |

Trading logs also live in `runtime/logs/` on the host. Use server time to locate the error and [redact sensitive data](faq.md#sharing-logs) before sharing.
