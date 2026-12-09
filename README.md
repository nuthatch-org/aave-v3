# aave-v3

A [nuthatch](https://github.com/nuthatch-org/nuthatch) nest: **Aave V3 on Ethereum**.

The Pool contract: supplies, borrows, repayments, liquidations, flash loans and reserve updates.

One binary, one config file, no graph-node, no gateway, no query fees.

## What it indexes

**Chain:** `mainnet`. **1 contract**, **15 tables**.

| alias | address |
|---|---|
| `c0` | `0x87870bca3f3fd6335c3f4ce8392d69350b4fa4e2` |

## Verified

Indexed blocks **25,791,631 to 25,811,567** and sealed **51,253 events**. Every table below is generated from the vendored ABIs, and the run above is what this nest actually decoded, not an estimate.

## Checked

On 2026-11-18, with nuthatch 5.22.0, a `--backfill 7200` run indexed from one public RPC (Tenderly's gateway). Over blocks **26,434,000 to 26,439,999** inclusive, the nest's row counts were compared with `eth_getLogs` for the Pool address and each event's topic0, asked of a different public RPC (publicnode) in 1,000-block chunks:

| event | nest | eth_getLogs |
|---|---|---|
| `Supply` | 1,513 | 1,513 |
| `Borrow` | 745 | 745 |

Both match.

```sh
nuthatch sql --dir . 'SELECT count(*) FROM "c0__supply" WHERE block_number BETWEEN 26434000 AND 26439999'
nuthatch sql --dir . 'SELECT reserve, count(*) AS supplies FROM "c0__supply" GROUP BY reserve ORDER BY supplies DESC LIMIT 5'
nuthatch sql --dir . 'SELECT block_number, tx_hash, "user", reserve, amount FROM "c0__borrow" ORDER BY block_number DESC, log_index DESC LIMIT 3'
```

## Run it

Measured with the `nuthatch` v5.25.4 release binary, from an empty directory, on an Alchemy mainnet endpoint:
clone in under 1 s, backfill of the last 50,000 blocks in 13 s (194,663 events), caught up to the tip
14 s after the command started (timestamps trimmed from the log lines below).

```console
$ nuthatch init --from https://github.com/nuthatch-org/aave-v3
✓ nest 'aave-v3' ready - aave-v3 on mainnet, 1 contract(s), 15 table(s), 0 anonymous event(s) skipped
$ cd aave-v3
$ nuthatch dev --dir . --backfill 50000 --seal-direct --rpc "$NUTHATCH_RPC"
INFO indexing nest 'aave-v3' on mainnet: 1 contract(s), 15 table(s), 0 anonymous skipped, finality Depth(64), window 20
INFO seal-direct backfill: 26541749..=26591685 (tip 26591749, 1-way)…
INFO ✓ sealing history done - 194663 events over blocks 26541749..=26591685 in 13s, 14481 ev/s
INFO ✓ caught up to tip at block 26591750 - 78 events in 0s, 216 ev/s; now following
```

In a second terminal:

```console
$ nuthatch sql --dir . 'SELECT count(*) FROM "c0__borrow"'
 count_star()
--------------
 11751
$ nuthatch sql --dir . 'SELECT reserve, count(*) AS supplies FROM "c0__supply" GROUP BY reserve ORDER BY supplies DESC LIMIT 3'
 reserve                                    | supplies
--------------------------------------------+----------
 0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2 | 9363
 0x2260fac5e5542a773aa44fbcfedf7c193bc2c599 | 8344
 0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48 | 2951
```

(Both reserves above are WETH and WBTC. Counts are from a run on 2026-12-09 and move with the chain.)

**Bring your own RPC.** `$NUTHATCH_RPC` is any Ethereum mainnet endpoint, for example a free Alchemy,
Infura or dRPC key; check it first with `nuthatch doctor --rpc "$NUTHATCH_RPC"`. The keyless endpoint
in `nuthatch.toml` (`https://eth.drpc.org`) is enough to follow the tip, but it is rate-limited: the same
`--backfill 50000` run without `--rpc` was answered with HTTP 429 on 2026-12-09 and never got past its
first range. Keep keys out of `nuthatch.toml`: it is pinned into the nest's content address and must never
carry a credential, which is why the key goes on the command line.

If port 8288 is taken, add `--listen 127.0.0.1:<port>` to `dev` and `--url http://127.0.0.1:<port>` to `sql`.
`dev` writes `.admin-token` into the nest directory; it is listed in `.gitignore`.

## Tables

```
c0__borrow
c0__deficit_covered
c0__deficit_created
c0__flash_loan
c0__liquidation_call
c0__minted_to_treasury
c0__position_manager_approved
c0__position_manager_revoked
c0__repay
c0__reserve_data_updated
c0__reserve_used_as_collateral_disabled
c0__reserve_used_as_collateral_enabled
c0__supply
c0__user_e_mode_set
c0__withdraw
```
