# Bitcoin On-Chain Statistics, Daily History (Maketo)

Daily Bitcoin blockchain counts since 2009: coins in existence, coins by age (HODL waves), coins by wallet size, active and new addresses, mining difficulty and hashrate. Counted on Maketo's own node.

**This copy ends on 30 Nov 2026.** Today's numbers, with charts, are on the live pages at
**[maketo.com](https://maketo.com/bitcoin/holding)**, updated every day. Each row links to its page.

## Files

One row per UTC day in every file.

| File | Rows | First day | What it holds |
|---|---|---|---|
| `bitcoin_supply_daily.csv` | 6,535 | 9 Jan 2009 | Coins in existence and how fast that number grows. |
| `bitcoin_supply_by_age_daily.csv` | 6,535 | 9 Jan 2009 | Share of all coins by how long ago they last moved (often called HODL waves). |
| `bitcoin_supply_by_wallet_size_daily.csv` | 6,533 | 11 Jan 2009 | Share of all coins by the size of the address that holds them. |
| `bitcoin_addresses_daily.csv` | 6,541 | 3 Jan 2009 | Addresses active that day, addresses used for the first time, and addresses ever used. |
| `bitcoin_mining_daily.csv` | 6,536 | 3 Jan 2009 | Mining difficulty and the network's computing power. |

## Columns

- `date`: the UTC day, as YYYY-MM-DD.
- `coins_created_btc`: all bitcoin created up to the end of that day.
- `growth_1y_pct`: how much the number of coins grew over the year before, in percent.
- Age columns (`under_1_day_pct` to `over_10_years_pct`): the share of all coins that last moved that long ago.
  The eleven columns add up to about 100.
- Wallet size columns (`under_0_01_btc_pct` to `10000_btc_or_more_pct`): the share of all coins held in addresses
  of that size. An address is not a person: one person can have many addresses, and an exchange address holds
  coins for many people.
- `active_addresses`: addresses that sent or received coins that day. Up to 19 Mar 2018 the count can read low,
  on the worst early days by up to about half, because the oldest kind of address cannot always be told apart.
  After that the gap is tiny.
- `new_addresses`: addresses used for the first time, counted over a 24-hour window. It can differ a little
  (under 1% on average) from the day's change in `addresses_ever_used`.
- `addresses_ever_used`: all addresses used at least once up to that day.
- `difficulty_trillions`: how hard it is to mine a block, in trillions.
- `hashrate_7d_avg_eh_s`: the network's computing power as a 7-day average, in exahashes per second. It is an
  estimate worked out from how fast blocks arrive.
- `source_url`: the Maketo page with today's number.

An empty cell means there is no number for that day.

## How the data is made

Maketo runs its own Bitcoin node and counts these numbers from the public blockchain, block by block.
No price is used anywhere in this dataset, and it holds no prices.

## Licence and credit

CC BY 4.0 ([https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)). You may copy, share and build on this data, including for commercial use,
as long as you credit Maketo with a link. Suggested credit:

> Source: Maketo, https://maketo.com/bitcoin/holding

## Updates

A new copy is published at the start of each month, ending on the last day of the month before.
The same data is on GitHub ([Maketocom/bitcoin-onchain-statistics](https://github.com/Maketocom/bitcoin-onchain-statistics)),
Hugging Face ([Maketocom/bitcoin-onchain-statistics](https://huggingface.co/datasets/Maketocom/bitcoin-onchain-statistics))
and Kaggle ([maketocom/bitcoin-onchain-statistics](https://www.kaggle.com/datasets/maketocom/bitcoin-onchain-statistics)).

This data is for learning and research. It is not financial advice.
