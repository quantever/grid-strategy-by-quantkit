# Lighter (Robinhood Chain) account setup

[Home](../../README.md) · [Add an account](#add-an-account) · [Configure a market](grid-strategy.md#configure-a-market) · [FAQ](faq.md#accounts-and-network)

## Referral requirement

**Only Lighter on Robinhood Chain is supported.** Use an account and API key on that chain. The account must be linked to referral code **`22269LUW`** to trade.

Sign in to [Lighter](https://app.lighter.xyz/), select Robinhood Chain and check the referrer's code before creating a key. Your own invitation code does not show who referred you.

## Prepare your credentials

1. Select the trading account and confirm the chain.
2. On the [API keys page](https://app.lighter.xyz/apikeys), note the **Account Index**. Create a dedicated API key and complete the authorization prompts.
3. Find the new key's **API Key Index**. Keep both indices together with the corresponding signing private key. Save it before closing any one-time display.

## Add an account

If trading is running, select **Overview → Stop trading process**. Go to **Accounts → Add account** and select **Lighter (Robinhood Chain)**.

> **Enter only the Lighter API signing private key.** Never enter your wallet private key or seed phrase.

![Lighter account form with an empty signing key field](../images/en/accounts.png)

| Field | What to enter |
| --- | --- |
| Account index | The decimal Account Index |
| API index | The API Key Index shown for this key. Check the value even if the field has a default |
| Trade requests per minute | A positive integer within your account's allowance. The default is 40. New orders and cancellations share the quota and may be temporarily rejected at the limit |
| API key (signing private key) | The signing private key for this API index. A public key cannot sign requests |

Saved keys are hidden. Leave the field blank when changing only the request limit. If you change the API index, enter the matching private key again.

## Sync markets

After saving, select the same exchange in **Markets** and click **Sync markets**. Then [add a market](grid-strategy.md#add-a-market).

A successful sync confirms that market data was retrieved. Account and referral checks run when trading starts.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Invalid index or signature | Check that the Robinhood Chain account, both indices and the private key match. Update the saved key if you replaced it |
| Referral mismatch | Check your referrer's code. For a timeout, [check connectivity](faq.md#market-sync) first |

Check open orders and positions before retrying. Never share private keys, account files or full screenshots of the API page.
