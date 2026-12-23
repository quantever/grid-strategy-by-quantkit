# Grid strategy guide

[Home](../../README.md) · [Grid strategy](grid-strategy.md) · [System & logs](system.md) · [FAQ](faq.md)

[Setup](#configure-a-market) · [Settings](#settings-reference) · [Apply](#apply-configuration) · [Trading controls](#start-pause-and-stop-trading) · [Overview](#monitor-a-grid) · [Recovery](#orders-and-positions-after-shutdown)

## How the grid works

Each grid uses **equal price spacing** and a **fixed entry quantity per level**. A long grid buys and places a sell one level higher. A short grid sells and places a buy one level lower.

- **The bounds are fixed.** The grid does not shift with the market.
- **There is no automatic stop-loss or exit.** A move outside the range does not close your position. Exposure can build up in a one-way market, and losses can continue to grow beyond the bounds.
- **Use only one grid per account and market.** Avoid manual trades and other bots on that market, even when entries are paused. The strategy checks positions against the exchange and stops the market on a confirmed [position mismatch](faq.md#position-mismatch).

## Configure a market

### Sync markets

1. Stop the trading process. Add a [Lighter (Robinhood Chain)](lighter.md) or [Aftermath](aftermath.md) account under **Accounts**.
2. Select the exchange under **Markets**. If the list is empty, click **Sync markets**. To use trend scoring, also click **Sync indicator markets** and check that Binance lists the corresponding market.

[Market missing or sync failed?](faq.md#market-sync) · [Configure a proxy](system.md#network)

### Add a market

Click **Add market**, select the account and market, and follow the walkthrough.

![Add a market, fill in the grid settings, save the draft and apply it](../images/en/grid-setup.gif)

The account and settings shown are for demonstration only.

### Settings reference

Start with **①–③**. **④ One-time position, ⑤ Trend and ⑥ Entry price protection** are optional. [Long grid example](#long-grid-example)

![Six numbered sections of the market editor](../images/en/grid-fields.png)

| ① Market | Meaning |
| --- | --- |
| Account and market | Choose where to run the grid. Each account can have only one grid per market |

| ② Trading settings | Meaning |
| --- | --- |
| Grid mode | **Long** buys first. **Short** sells first. With Trend off, **Auto** places orders on both sides when flat. Once a position exists, it adds in that direction and closes in the opposite direction. With Trend on, the score determines the entry direction |
| Entry policy | **Fixed** uses successive levels. **Sparse** widens entry spacing while keeping exits one level away. After a long entry at 1,000 with spacing 10, the next planned entries are 980, 950 and 910 |
| Target | Run, Pause entries or Stop. See [trading controls](#start-pause-and-stop-trading) |
| Enable position growth cooldown | If net growth in one direction reaches three order sizes in three minutes, the grid tries to cancel entries in that direction and pauses additions for up to ten minutes. A reverse move of at least two order sizes can end the cooldown early. Exit orders remain managed |
| Restore grid history | Resume eligible orders and positions awaiting closure. Clear this to start from the current position after [clearing old orders](#restore-or-start-fresh) |

| ③ Grid settings | Meaning |
| --- | --- |
| Lower price and upper price | Fixed grid boundaries |
| Fixed grid spacing | Price difference between adjacent levels |
| Order size (base asset) | Entry quantity per level. On BTC, 0.01 means 0.01 BTC per level |
| Account position limit | Includes existing exposure. At the limit, new entries in that direction stop. Open orders can still fill and exceed the limit. There is no automatic reduction. Leave blank for no limit |
| Entry orders | Target number of open entry orders per direction. One extra order may appear briefly during adjustments |
| Minimum entry distance (levels) | Minimum distance from the order book midpoint. A value of 0 still skips the midpoint |
| Exit order range (levels) | How far ahead to place exits. A buffer delays cancellation beyond the range. The grid can place remaining quantities when levels return within range |

| ④ One-time position | Meaning |
| --- | --- |
| No new position | Use grid entries only |
| Place orders to build a position | Submit additional orders. Positive quantities go long, negative quantities go short. Leave the price blank to follow market prices. **These orders can exceed the account position limit** |
| Take over holdings | Enter the quantity and cost basis of an existing position. The grid may place exit orders for it |
| Modify, keep or cancel a task | You can change the quantity during a task but cannot reverse direction. Pausing entries attempts to cancel working orders for the task. It can continue on resume. Canceling does not undo fills |

| ⑤ Trend | Meaning |
| --- | --- |
| Enable | Scores use Binance candles. The range is 0–100, with 50 neutral. Higher scores indicate a stronger uptrend and lower scores a stronger downtrend |
| Interval and bars | Choose 6–12 bars. The 1m and 5m scores update every minute. The 15m, 30m, 1h and 4h scores update every five minutes |
| Long start and pause scores | Start above the start score and pause below the pause score. With 60 and 45, the previous state holds from 45 through 60 inclusive |
| Short start and pause scores | Start below the start score and pause above the pause score |
| Single direction and Auto | In Long or Short mode, omitting the pause score allows entries when the start threshold is met. Auto requires all four thresholds. Exit management continues while entries are paused |

| ⑥ Entry price protection | Meaning |
| --- | --- |
| Enable and sampling period (seconds) | Collect midpoint prices for a full period before comparing the current midpoint with the sample median. New entries pause during initial sampling |
| Allowed deviation (quote asset) | With a median of 100 and a deviation of 2, entries pause below 98 or above 102. Existing orders may still fill |

### Long grid example

![Buy 0.1 at 98, close at 100 and place another buy when eligible](../images/en/grid-cycle.gif)

<details>
<summary>Show settings and fills</summary>

This fictional example illustrates the mechanics and is not trading advice.

| Setting | Example |
| --- | --- |
| Target | Run |
| Grid mode / Entry policy | Long / Fixed |
| Lower / upper price | 80 / 120 |
| Spacing / order size | 2 / 0.1 |
| Account position limit | 1 |
| Entry orders / minimum distance | 3 orders / 1 level |
| Exit order range | 10 levels |
| One-time position | No new position |
| Restore history, cooldown, trend and price protection | All off |

Assume no position or open orders, a midpoint of 100 and orders that meet exchange requirements.

| Price movement | Grid action |
| --- | --- |
| Start at 100 | Try to place buys for 0.1 each at 98, 96 and 94 |
| The buy at 98 fills completely | Try to place a closing sell for 0.1 at 100 |
| Price returns to 100 and the sell fills | Gross P&L is `(100 − 98) × 0.1 = 0.2` before fees. The grid can buy again at 98 when eligible |
| Price falls to 94 instead | If all three buys fill without exits, the position is 0.3. Falling below 80 does not trigger a stop-loss |

</details>

## Apply configuration

| Action | Result |
| --- | --- |
| **Save draft** | Keep edits on the page until you apply them |
| **Apply configuration** while stopped | Write settings for the next start. If saving fails, correct the fields indicated on screen |
| **Apply configuration** while running | Successful changes take effect immediately and **may place or cancel orders**. If reload fails, check [Trading logs](system.md#view-logs) |

## Start, pause and stop trading

**Before you start**

- [ ] Confirm the exchange, account, market, open orders and positions.
- [ ] For a new grid, clear old orders and decide whether to take over holdings or build a position.
- [ ] Check direction, bounds, order size and position limit.
- [ ] Stop manual trading and other bots on this account and market.

Click **Start trading process** in **Overview**. **Every market set to Run may place real orders immediately.**

![Start the process, pause entries, stop one market and stop all trading](../images/en/grid-trade-controls.gif)

| Action | New entries | Manage exits | Dashboard |
| --- | --- | --- | --- |
| Close browser or SSH tunnel | Unchanged | Unchanged | Can reopen |
| Markets → Pause entries | Paused for this market | Yes | Available |
| Markets → Stop | Stopped for this market | No | Available |
| Overview → Stop trading process | All markets stopped | No | Available |
| `docker stop quantkit-grid` | All markets stopped | No | Unavailable |

After changing a target in **Markets**, click **Apply configuration**. Select **Run** to resume. A stopped market must resume before you can pause entries.

**Pausing or stopping attempts to cancel entry orders. Existing exit orders can still fill.**

## Monitor a grid

In **Overview**, check the process at the top right, then each market's status and last sample time. This example uses simulated data.

![Numbered overview of a running short grid](../images/en/overview-guide.png)

| No. | Field | What to check |
| --- | --- | --- |
| ① | Trading process | Check individual markets even when the process is running |
| ② | Market status | Compare the badge with the target at the bottom. If they differ, check that you applied your changes |
| ③ | Reference price and orders | Compare price with the grid bounds. Buy and sell counts refer to working orders, not fills |
| ③ | Positions and P&L | Compare the account position with its limit. Positive signed grid quantity means long, negative means short. Realized gross P&L excludes fees |
| ④ | Entries | Compare configured and current direction, range and spacing |
| ⑤ | Trend score | Compare the score with start and pause thresholds. The example shows a score of 35 for a short grid |
| ⑥ | Last sample | If stale, check orders and positions on the exchange first |

[Startup failed](faq.md#startup-failure) · [No entries](faq.md#no-entry-orders) · [Market stopped](faq.md#unexpected-stop) · [Slack alerts](system.md#notifications)

## Orders and positions after shutdown

A normal shutdown attempts to cancel entries and outstanding position-building orders. It leaves exits open and does not close positions. Network failures, forced shutdowns or timeouts may leave orders active. **Check open orders, fills and positions on the exchange.**

An unfinished one-time task does not resume automatically after normal shutdown. Verify the position and orders before setting a new quantity. For an unexpected exit, see [Restarting](faq.md#restarting).

### Restore or start fresh

Stop the previous grid and check fills, orders and positions. A grid stopped by a [position mismatch](faq.md#position-mismatch) cannot be restored.

```mermaid
flowchart TD
    A{Resume the old grid?} -->|Yes| B[Keep the original runtime directory]
    B --> C[Select Restore grid history]
    A -->|No| D[Cancel all old orders including exits]
    D --> E[Check positions and clear Restore grid history]
    E --> F{Take over holdings?}
    F -->|Yes| G[Enter quantity and cost basis]
    C --> H[Save draft and apply configuration]
    G --> H
    F -->|No| H
```

If the process is stopped, start it manually in **Overview** after applying the configuration.

## Exit the strategy

**Stopping a grid does not close your position or cancel every order.**

1. In **Markets**, select **Stop**, apply the configuration and confirm the market has stopped. To stop all markets, stop the trading process in **Overview**.
2. On the exchange, select the correct account and market. Cancel remaining orders, including exits. Confirm cancellations and check for fills during cancellation.
3. Check the position. To exit fully, handle any remaining exposure and confirm both positions and open orders are zero.
4. If you stop using the software and no other markets need those credentials, revoke the API key or agent authorization on the exchange.
