# Aftermath account setup

[Home](../../README.md) · [Add an account](#add-an-account) · [Configure a market](grid-strategy.md#configure-a-market) · [FAQ](faq.md#accounts-and-network)

## Referral requirement

The trading account's **main wallet** must be linked to referral code **`everyone`**, even when an agent wallet signs transactions.

For an existing account, check the main wallet's referral status. See [Aftermath perpetuals referrals](https://docs.aftermath.finance/perpetuals/referrals).

## Prepare your credentials

1. Sign in with your main wallet. Under **Perpetuals → Accounts**, select a trading account or [create one](https://docs.aftermath.finance/perpetuals/tutorials/creating-an-account).
2. Copy the numeric **Account ID** from the account details. Check the margin and positions to identify the right account. A wallet address or nickname will not work here.
3. To use an agent, select the trading account with your main wallet, enter the agent wallet's Sui address and approve the authorization. See [Agent wallets](https://docs.aftermath.finance/perpetuals/architecture/account/agent-wallets).

| Wallet type | Address and private key to use |
| --- | --- |
| Main wallet | The main wallet's address and signing private key |
| Agent wallet | The authorized agent wallet's address and signing private key |

**The signing wallet needs SUI for gas.** Check its balance separately from trading margin. If an agent signs, check the agent's balance.

## Add an account

If trading is running, select **Overview → Stop trading process**. Go to **Accounts → Add account** and select **Aftermath**.

> **Enter the signing key only on a trusted device. Never enter a seed phrase.** Keys are recoverable from account files and backups. [Restrict access](installation.md#backups).

![Aftermath account form with account ID, wallet address and wallet type](../images/en/accounts-aftermath.png)

| Field | What to enter |
| --- | --- |
| Aftermath account ID | Numeric ID of the trading account, including when an agent signs on its behalf |
| Wallet address | Full Sui address of the signing wallet |
| Wallet type | Main wallet or Agent wallet, matching the address |
| Signing private key | The private key for that address, starting with `suiprivkey1` |

Saved keys are hidden. Enter the corresponding key again if you change the wallet address.

## Sync markets

After saving, select Aftermath in **Markets** and click **Sync markets**. Then [add a market](grid-strategy.md#add-a-market).

A successful sync confirms that market data was retrieved. Account and referral checks run when trading starts.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Cannot save key | Check the format and remove stray spaces or line breaks |
| Signing address mismatch | The wallet type, address and private key must match |
| Permission denied | Check the Account ID. Agent authorization may have been revoked, or may apply to a different account |
| Insufficient gas | Check available SUI at the signing address |
| Referral check failed | Check the main wallet's referral status. For a timeout, [check connectivity](faq.md#market-sync) first |

If you are unsure whether a transaction went through, check the blockchain record, open orders and positions before retrying.
