# gate.io futures: Which Settlement Should You Trade, What Does It Cost, and How Do You Connect the API? (VIP Fee Table, SBE Endpoints, Order Book Rebuild)

Gate (the brand long written as gate.io, now served from gate.com) lists crypto futures in three settlement types: BTC-settled, USDT-settled and USD1-settled, with contracts such as `BTC_USD1` and dedicated WebSocket endpoints for each. On USDT-margined futures the taker fee is 0.0500% at VIP 0 and drops to 0.0160% at VIP 16 for top-tier contracts. The rest of this page is the verified detail behind those two sentences: the full VIP fee ladder, the endpoint map, the decimal-size migration that silently rounds your order size if you skip it, and the six steps Gate itself publishes for keeping a local order book in sync.

> **Quick answer for most readers.** Manual trading a few times a month: use the web or app terminal, and spend your attention on which VIP tier you land in, since that sets your taker fee. Writing code: start on testnet, connect with the decimal-size header from your first run, and treat SBE as a second step once JSON works. 👉 [Open a Gate futures account and see your starting VIP tier](https://bit.ly/GateVIP)

## What Gate's own futures page claims, and what those numbers are worth

Gate's futures landing page displays a 24-hour trading volume of 20,992,806,100.7 USD, 63M+ registered users and 1050+ available trading pairs, and describes "over 10 years of stable operation" with a matching engine pitched at extreme-market conditions. These are marketing-page figures with no stated methodology or cut-off date, so treat them as the platform's self-description rather than audited statistics.

The pair count on that same page is inconsistent: the stat block says 1050+, and a section further down says "Over 450+ tradable futures". Both appear on one page, so the honest reading is that the contract count is somewhere in the hundreds and the exact number depends on what you count (settlement variants, delisted contracts, testnet instruments). If a specific contract list matters to your strategy, pull it from the API rather than from a banner.

The tools listed on that page are Iceberg Pro (splitting a large order into smaller ones to reduce slippage), TWAP (time-sliced order placement), trading bots with a smart-analysis front end, and copy trading. None of these change the fee you pay, and none of them replace the API if you are automating.

## Settlement types and the endpoints that go with them

Gate's API documentation covers three settlement families, and the WebSocket base URLs differ by family. This table only lists endpoints that appear in Gate's current documentation.

| Settlement | Contract example | WebSocket endpoint (verified in docs) |
| --- | --- | --- |
| USDT-settled | `BTC_USDT` | `wss://fx-ws.gateio.ws/v4/ws/usdt` |
| USD1-settled | `BTC_USD1` | `wss://fx-ws.gateio.ws/v4/ws/usd1` |
| BTC-settled | (BTC-margined contracts) | documented testnet example: `wss://fx-ws-testnet.gateio.ws/v4/ws/btc` |

SBE (Simple Binary Encoding), Gate's binary push format, is documented against the USDT-settled endpoint: production `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe`, testnet `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe`. If you plan to consume market data at volume, that is the endpoint to benchmark, because Gate recommends SBE explicitly for faster updates and lower bandwidth.

## The fee ladder, as published in Gate's fee-structure announcement

Gate announced a spot and futures fee-structure adjustment effective 9 April 2026. The futures side of that announcement covers USDT-margined taker fees by VIP level; maker fees for futures and the market-maker rebate schedule sit in the Fee Center and the MM program, not in the table below.

| VIP level | USDT-margined futures taker fee |
| --- | --- |
| VIP 0 | 0.0500% |
| VIP 1 | 0.0500% |
| VIP 2 | 0.0500% |
| VIP 3 | 0.0480% |
| VIP 4 | 0.0480% |
| VIP 5 | 0.0450% |
| VIP 6 | 0.0420% |
| VIP 7 | 0.0375% |
| VIP 8 | 0.0350% |
| VIP 9 | 0.0320% |
| VIP 10 | 0.0300% |
| VIP 11 | 0.0280% |
| VIP 12 | 0.0260% |
| VIP 13 | 0.0240% |
| VIP 14 | 0.0220% |
| VIP 15 | 0.0180% (Group A) / 0.0200% (Group B) / 0.0220% (Group C) |
| VIP 16 | 0.0160% (Group A) / 0.0180% (Group B) / 0.0200% (Group C) |

Two details in that schedule affect real cost. First, from VIP 15 upward the taker fee depends on contract group: Group A is `BTC_USDT`, `ETH_USDT`, `SOL_USDT` and `XRP_USDT`; Group B is a named list of mid-tier contracts including `BNB_USDT`, `DOGE_USDT`, `LINK_USDT` and `LTC_USDT`; Group C is everything else. Second, the same announcement sets the spot `USDC/USDT` pair at 0% maker and 0% taker, and states that volume from that pair does not count toward VIP level calculation, which matters if you were using it to climb tiers.

Fees change, and a schedule published in March is not a substitute for the live page on the day you size a position. 👉 [Check the current futures fee schedule on Gate's Fee Center](https://www.gate.com/fee?ref=BVgVBl9c)

## Connecting to the futures WebSocket API

Every request is a JSON object with six fields. `time` (integer), `channel`, `event` and `payload` (array) are required; `id` is an optional echo so you can match responses to requests; `auth` carries credentials when the channel is private. `event` accepts `subscribe`, `unsubscribe`, `update`, `all` and `api`.

Authenticated channels use a fixed signature string:


channel=<channel>&event=<event>&time=<time>


You HMAC-SHA512 that string with your API secret and send the result in the `auth` field alongside `method: "api_key"`, your `KEY` and the `SIGN`. The API key and secret come from the account console, which is the same place you generate them for REST.

Three operational rules catch people out:

**The server pings you.** Gate's documentation states it plainly: the server initiates the ping, and a client that does not reply gets disconnected. Your reconnect logic needs to handle silent drops, not just clean closes.

**Upgrades arrive as a channel message.** Before a service upgrade, connected clients receive a `futures.system` update: `{"type": "upgrade", "msg": "The connection will soon be closed for a service upgrade. Please reconnect."}`. Treat it as a signal to reconnect immediately rather than waiting for the socket to die.

**Errors are numbered.** `1` is an invalid argument struct, `2` an invalid argument, `3` a service error and `4` an authentication failure. Code 1 usually means your payload shape is wrong, not that the channel does not exist. 👉 [Create a Gate account to generate the API key and secret the auth field needs](https://bit.ly/GateVIP)

## Decimal contract sizes: the header that decides whether your fills are rounded

Gate now supports fractional contract sizes, and pushes sizes and volumes as strings that may contain decimals. You opt in per connection by adding an HTTP header when you open the socket:


X-Gate-Size-Decimal: 1


Without that header, pushes keep the original integer types, and any decimal is rounded down. Gate's own example: sizes of `1.1`, `1.5` and `1.7` all arrive as `1`. For a strategy that sizes positions in fractions of a contract, that is a silent 40% under-fill, not a warning.

Gate's documentation also states that integer pushes will be taken offline at a date to be announced, and asks integrators to switch to string pushes as soon as possible. Fields affected include `size` on `futures.trades`, `total_size` on `futures.tickers`, `a.s` and `b.s` on `futures.order_book_update` and `futures.order_book`, `size` on `futures.positions` and `futures.usertrades`, `iceberg`, `left` and `size` on `futures.orders`, `v` on `futures.candlesticks`, and the liquidation and ADL channels. If your parser does `int(payload["size"])` anywhere, that line is now a bug.

## SBE: endpoints, schema versions, and the decode order

SBE is worth the setup cost only if you are consuming high-frequency market data. The mechanics:

**Endpoint.** Append `/sbe` to the USDT-settled URL. Production is `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe`; testnet is `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe`.

**Schema selection.** Pass `?sbe_schema_id=1` to pin a version. Supported values are `0` and `1`. Omit it and you get the latest schema. An invalid id triggers a system notification after connection and gets adjusted to the latest version; an outdated id triggers a notification reminding you to upgrade, but the connection still runs the old schema you asked for. That last behaviour is deliberate, so you can test incompatible-upgrade handling against the testnet.

**Mixed protocol.** One connection carries both formats. Requests and first responses use JSON, data pushes use SBE, and opcode distinguishes them: `opcode 1 = JSON`, `opcode 2 = SBE`.

**Decoding.** Each binary frame is a MessageHeader followed by a message body. Read the header first to get `blockLength`, `templateId`, `schemaId` and `version`; pick the decoder by `schemaId` (`0` old, `1` new), then determine message type by `templateId` before decoding the body. The schema XML files are published in Gate's `gatews` repository, with separate prod and testnet files.

**Channel coverage.** SBE supports a subset: `futures.trades`, `futures.order_book`, `futures.rpi_order_book`, `futures.order_book_update`, `futures.book_ticker`, `futures.obu`, `futures.rpi_obu`, `futures.candlesticks`, `futures.tickers`, `futures.usertrades`, `futures.positions` and `futures.orders`. Subscribing to anything else over SBE returns a subscription failure. Official client bindings exist for Python and Go.

## Rebuilding the order book: Gate's six steps, and why the naive version breaks

Gate explicitly recommends `futures.order_book_update` over `futures.order_book` for streaming depth, on the grounds that it gives more timely updates with less traffic. The documented procedure for a correct local book:

1. Subscribe to `futures.order_book_update` with a level and frequency, for example `["BTC_USDT", "100ms", "100"]` for the top 100 levels at 100ms.
2. Cache the incoming notifications. Each one carries `U` (first update ID) and `u` (last update ID) for the range it covers.
3. Fetch a REST snapshot and record its ID as `baseID`, for example `https://api.gateio.ws/api/v4/futures/usdt/order_book?contract=BTC_USDT&limit=10&with_id=true`.
4. Walk the cache and find the first notification satisfying `U <= baseId+1` and `u >= baseId+1`, then start consuming from there. Sizes in these notifications are absolute values: replace the size at the price level, and delete the level when size is `0`.
5. Discard notifications where `u < baseID+1`. If `baseID+1` is less than the first cached notification's `U`, your snapshot is already behind and you go back to step 3.
6. If a later notification satisfies `U > baseID+1`, you have lost packets. Rebuild from step 3.

Step 5 and step 6 look similar and are not: one means the snapshot was stale when you took it, the other means the stream dropped messages after you started. Handling only one of them is the usual source of a book that drifts and never recovers.

## What changed most recently in the futures API

Gate's changelog runs through 25 August 2026, and several entries change behaviour rather than adding convenience:

- **`futures.adl_warning`** (25 Aug 2026) is a new public channel for market-level auto-deleveraging risk warnings. Gate's note clarifies the three market-level risk states and how they relate to individual positions and actual ADL events, which is the distinction that matters: a market-level warning is not a notice about your account.
- **`futures.orders_v2`** is available on live and testnet, but only to UTA3.0 users of the USDT-settled futures WebSocket. It pushes order creation, fills, amendments and cancellations with order-management-system and matching-engine millisecond timestamps, and excludes clearing information.
- **`futures.contract_info`** (20 Aug 2026) pushes contract precision data (quanto multiplier, order price precision, mark price precision) plus risk-limit tier changes, so precision no longer has to be hard-coded.
- **`futures.public_liquidates`** now aggregates: multiple liquidations of the same contract inside one window arrive as a batch array instead of the surplus being dropped.
- **`futures.obu`** on testnet now pushes the first snapshot before the subscription response rather than after. That is a behaviour change for anyone who treats "response received" as "snapshot ready"; mainnet rollout is separate.
- **`market_order_slip_ratio`** was added to `futures.orders`, `futures.order_place` and `futures.order_batch_place` for setting a market order's maximum slippage.

## Common pitfalls, and who should skip Gate futures

**You are reading a stale doc.** The `us.gate.com` English documentation snapshot has a changelog that stops at 18 November 2024 and never mentions USD1 contracts, SBE, `futures.adl_warning`, `futures.orders_v2` or `futures.contract_info`. Build against the gate.com or gate.io developer docs. The 18 November 2024 change also removed the `10`-level and `1000ms` options from `futures.order_book_update`, so old sample code that requests them fails.

**You are streaming depth from the wrong channel.** `futures.order_book` still exists, and Gate still tells you not to use it for updates.

**You only trade spot.** Nothing here applies, and the futures fee table will mislead you. Spot VIP 0 is 0.1000% maker and taker, or 0.0900% with the GT discount.

**You need fiat on-ramp specifics.** Minimum deposits, local payment rails, KYC requirements and regional availability are not covered by the documentation reviewed for this article, so verify them in your account's deposit page before planning around them.

**You read ticker fields that no longer exist.** `volume_24h_btc` and `volume_24h_usd` are deprecated in favour of `volume_24h_base`, `volume_24h_quote` and `volume_24h_settle`. Also worth knowing: `is_internal` on `futures.trades` marks trades where the insurance fund or ADL users took over liquidation orders. Those prints can deviate from the visible book and are excluded from candlesticks, so they will distort a naive volume or VWAP calculation.

## How to decide

Trading manually, a few positions a week: the terminal is enough, and your decision is really about which VIP tier you sit in, since VIP 0 to VIP 2 all pay 0.0500% taker while VIP 5 is already at 0.0450%. Running a strategy: connect testnet first, send `X-Gate-Size-Decimal: 1` from the very first connection, and confirm your parser handles string sizes before you touch real capital. Market making or anything latency-sensitive: SBE plus the six-step book rebuild, and budget time for the `U`/`u` gap logic, because that is where local books fail.

Before you fund anything, check two things on the live site rather than in an article: your actual fee tier after any deposit, and whether futures trading is available in your jurisdiction. Fee schedules and availability are the two facts that change without much notice.

👉 [Open a Gate futures account and start on testnet before you go live](https://bit.ly/GateVIP)
