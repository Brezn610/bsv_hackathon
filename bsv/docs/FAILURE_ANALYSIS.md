# Three live runs failed in a row: what broke and how it was fixed

On 31 October 2026 the full loop (budget on Base Sepolia → withdrawal on BSV mainnet → model decides → HTTP 402
payment) failed three times in a row, each time for a new reason. Our offline tests had not covered any of the three.

| Run | What we saw | Cause | Fix |
| --- | --- | --- | --- |
| Intent 11 | The watcher refused to co-sign. Nothing moved | The vault held several coins and spends all of them at once. The fee was 138 sats, but the agent always reserved 100, so the total went over the approved limit | Reserve grows with the number of coins ([`dc7fd65c`](https://github.com/Brezn610/bsv_hackathon/commit/dc7fd65c1)) |
| Intent 12 | The agent paid 1,000 sats and got HTTP 431 instead of an answer | The payment travels in a request header together with its unconfirmed parent transactions. After several quick runs it was larger than Node's default 16 KB header limit | The paid API accepts headers up to 1 MB ([`dcafa675`](https://github.com/Brezn610/bsv_hackathon/commit/dcafa675f)) |
| Intent 13 | The watcher refused to co-sign | The wallet app had returned a transaction id for a 5,000-sat deposit but had never broadcast it. The next withdrawal tried to spend a coin the network did not know | Check the network after each deposit and post the same signed transaction again if it is missing; spend only coins the watcher can see ([`5dba0bdf`](https://github.com/Brezn610/bsv_hackathon/commit/5dba0bdf6)) |

## The watcher was right

In two of the three runs the visible error was "the watcher refuses". Loosening its check would have made the runs
pass and removed the protection the project is about. The rules stayed as they were, and the fixes went into the code
that builds the transactions.

## The first fix was itself corrected by measurement

For intent 11 we first assumed two coins, so about 90 sats per extra coin, and the reserve became `100 + 90` per extra
coin. Intent 12 then spent 7 coins and paid 157 sats, about 19 per extra coin, so the reserve became `100 + 25`. With 90,
the agent would have left part of its approved budget unused on every run with several coins.

The measured rate also shows that the first assumption was off: at 19 sats per extra coin, a fee of 138 fits about six
coins, not two. (Calculated afterwards from the two fees. The commit message of `dc7fd65c` still says two.)

## Side effects we also fixed

- After a failed withdrawal, the remote agent service kept waiting up to 15 minutes for a receipt that could never
  arrive, which blocked the next run. A failed withdrawal now cancels that wait (`dc7fd65c`).
- The re-broadcast has its own tests: already on the network, missing and posted once, still missing after posting
  ([`test/ensure-broadcast.test.ts`](../test/ensure-broadcast.test.ts)).

## What is still open

- A client can still pay and then fail to get its answer if the merchant's server rejects the request after payment.
  The larger header limit makes this unlikely here. It does not solve it for merchants we do not control.
- The header fix has no test with a deep chain of unconfirmed parents.
