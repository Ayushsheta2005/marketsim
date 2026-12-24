# MarketSim

A single-threaded C++20 limit order book and matching engine, with a replay tool for LOBSTER market-data files and a
set of latency and throughput benchmarks.

- **Matching:** price-time priority, partial fills, cancels and in-place reductions, with integer tick prices.
- **Order storage:** one contiguous slot pool with intrusive linked lists, so a cancel never shifts or scans other
  orders.
- **Replay:** reads LOBSTER message files (NASDAQ order flow exported as CSV) and checks them against the paired
  order-book snapshots.
- **No dependencies** beyond the standard library, CMake and a C++20 compiler.

It covers the systems layer of an exchange. There is no strategy, price prediction, networking or multi-threading.

Cancel cost does not grow with the queue: in `bench_cancel_stress`, the time per cancel is about the same with 5,000
and with 80,000 orders resting at one price. See [Benchmarks](#benchmarks) for what each program measures.

## Architecture

```mermaid
flowchart LR
    csv["Order CSV"] --> replay["replay_market_data"]
    msg["LOBSTER messages"] --> lob["replay_lobster_messages"]
    msg --> full["validate_market_data_replay"]
    snap["LOBSTER snapshots"] --> full
    msg --> trans["validate_market_data_transitions"]
    snap --> trans
    replay --> book["OrderBook"]
    lob --> book
    full --> book
    bench["Benchmarks"] --> book
    book --> trades["Trades, best bid and ask, snapshots"]
    trans --> report["Match and mismatch counts"]
    full --> report
```

Parsing and validation live in `src/MarketDataReplay.cpp`; matching lives in `src/OrderBook.cpp` and knows nothing
about file formats. The transition validator works on the two files alone and does not use `OrderBook`.

Inside the book, every order sits in one `std::vector<OrderNode>`. Links between orders are indices into that vector:

```mermaid
flowchart TB
    levels["Price maps<br/>price to head and tail slot"] --> pool
    ids["Hash map<br/>order id to slot"] --> pool
    free["Free list<br/>slots to reuse"] --> pool
    subgraph pool["Slot pool: one price level"]
        direction LR
        n1["Slot 4<br/>oldest order"] <-->|next / prev| n2["Slot 9"] <-->|next / prev| n3["Slot 7<br/>newest order"]
    end
```

| Operation | Cost (P = active price levels) |
|---|---|
| Best bid or ask | O(1), first element of an ordered map |
| Add without a match | O(log P) level lookup, O(1) append |
| Match | O(1) per fill, always from the oldest order at the best price |
| Cancel | O(1) average hash lookup, O(log P) level lookup, O(1) unlink |

## Quickstart

You need CMake 3.20 or newer and a C++20 compiler (checked with GCC 13.3 on Linux; developed with AppleClang).

```bash
git clone https://github.com/Ayushsheta2005/marketsim && cd marketsim
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

`./scripts/run_all.sh` does the same and then runs the throughput benchmark.

### Market-data replay

`data/` holds a small test sample in LOBSTER format: 10 messages and the matching 2-level snapshots.

```bash
# Replay messages and print a summary
./build/marketsim_demo data/sample_market_message.csv

# Rebuild the book from empty and compare it with every snapshot
./build/marketsim_validate data/sample_market_message.csv data/sample_market_orderbook.csv 2

# Check that each message explains the change between two consecutive snapshots
./build/marketsim_validate_transition data/sample_market_message.csv data/sample_market_orderbook.csv 2
```

The last argument is the number of price levels in the snapshot file, and it must match the file. Real market data is
not redistributed here. To use some, download a free sample from [lobsterdata.com](https://lobsterdata.com) and pass
its `message` and `orderbook` files with the depth given in the file name.

The two validators answer different questions:

- **`marketsim_validate`** exercises `OrderBook`. It starts empty, so it only fits files that contain every order from
  the start. A regular-session LOBSTER file opens with orders already resting, and the first snapshots will not match.
- **`marketsim_validate_transition`** takes the first snapshot as given and checks each later step. It tests the message
  parsing and the meaning of each message type, not the matching engine. When a full visible side loses a level and a
  hidden one moves up, it reports the step as unverifiable instead of counting it as a match.

LOBSTER message types: 1 adds an order, 2 reduces it, 3 deletes it and 4 executes against it. Types 5 to 7 (hidden
execution, cross trade, halt) are counted and leave the visible book unchanged. Executions arrive already matched, so
they reduce the named order and do not run the matching loop.

## Benchmarks

```bash
./build/bench_order_book 1000000          # throughput and average cost
./build/bench_order_book_latency 100000   # percentiles of 128-event batch averages
./build/bench_deep_order_book 1000000     # book seeded with 4,000 orders on 200 levels
./build/bench_cancel_stress               # cancel cost from 5,000 to 80,000 resting orders
```

No results are recorded in this repository yet, so run them on your own machine. How to read the output:

- **The percentiles are not single-event latencies.** Each sample is the average over a batch of 128 events, because on
  the Apple laptop this was written on, one event takes about as long as one clock tick (~42 ns). A p99 of X ns means
  that 99% of batches averaged at most X ns per event. Averaging hides slow individual events, so this says nothing
  about the tail latency of a single event. 100,000 events make 781 batches, so the p99 is set by the slowest eight.
- **The headline workload is the easy case.** `bench_order_book` and `bench_order_book_latency` repeat add, add, cross,
  cancel, and never hold more than two resting orders. `bench_deep_order_book` is closer to a real book.
- **All order flow is synthetic** and generated in memory before the clock starts, so parsing is not included.

## Tests

`ctest` runs two dependency-free test programs. They use a `CHECK` macro that stays active in Release builds.

- `tests/test_order_book.cpp` (32 cases): partial and full fills in both directions, FIFO order after cancelling the
  head, middle or tail, slot reuse under add/cancel churn, volume conservation, and depth snapshots.
- `tests/test_market_data_replay.cpp` (48 cases): CSV and LOBSTER parsing, malformed input, each message type, and both
  validators.

## Design decisions

- **A slot pool instead of `std::list`.** Orders stay in contiguous memory and freed slots are reused, so there is no
  list-node allocation per order. The id-to-slot `std::unordered_map` still allocates one node per resting order.
- **Ordered maps for price levels.** `std::map` keeps the best price first and handles any price range. An array
  indexed by tick would be faster for a narrow, known range.
- **Batched timing.** The latency benchmark also prints the naive per-event timing next to the batched one, so the
  effect of the coarse clock stays visible.
- **Integer prices and timestamps.** Prices are integer ticks, and LOBSTER timestamps are parsed as whole nanoseconds
  without going through floating point.

More detail is in [docs/design.md](docs/design.md).

## Limitations

- Limit orders only: no market, stop, IOC or iceberg orders, and no self-trade prevention.
- `add_order` returns an empty trade list for a duplicate id or a non-positive quantity, so the caller cannot tell a
  rejected order from one that rested.
- Input is text (CSV). There is no binary NASDAQ ITCH parser.
- Snapshots add up every order at each visible level, so validation time grows with book depth.
- The matching engine has been checked on synthetic data only; see the note on the two validators above.

## Repository layout

```
include/      Order, OrderBook and replay interfaces
src/          matching engine, parsers and validators, command-line tools
tests/        the two test programs
benchmarks/   throughput, batch percentiles, deep book, cancel scaling
data/         small test samples
docs/         design notes
scripts/      run_all.sh: build, test and benchmark in one step
```

## License

MIT © 2026 Ayush Sheta
