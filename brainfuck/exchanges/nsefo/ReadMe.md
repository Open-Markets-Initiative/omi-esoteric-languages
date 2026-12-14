# Nse Futures and Options Basic

The programs generated from what Nse Futures and Options Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `brainfuck/protocols`; what is here is this venue's — the handshake it declares, and the book its own reference price bands.

## The venue, end to end

A venue is declared as components that talk through one internal protocol, and each of them is a program here. Each reads its input and writes its output, so they join with a pipe: what one writes is what the next reads.

| Program | Reads | Writes | What happens |
| --- | --- | --- | --- |
| `NseFo.Gateway.bf` | `NseIndia.NseFo.OrderEntry.Nnf.v9.50` | `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic` | a client's requests become the venue's own orders, under the session chart |
| `NseFo.Market.bf` | `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic` | `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic` | the venue's own orders become its own events, by the trading chart |
| `NseFo.Mtbt.Feed.bf` | `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic` | `NseIndia.NseFo.Mtbt.Tbt.v7.1` | the venue's own events become market data, by the transforms |

From the root of the repository, one published run through all of it - `xxd` turns the hexadecimal of a published frame into bytes and back:

```
xxd -r -p < brainfuck/exchanges/nsefo/runs/gateway/crossing.frame \
  | bf brainfuck/exchanges/nsefo/NseFo.Gateway.bf \
  | bf brainfuck/exchanges/nsefo/NseFo.Market.bf \
  | bf brainfuck/exchanges/nsefo/NseFo.Mtbt.Feed.bf \
  | xxd -p
```
Every such join is stated in `manifest.json` at the root, as two files that hold the same bytes - what one program wrote and what the next was given - and `python3 check.py` holds each pair to it.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic`
- Engine `NseIndia.NseFo.FuturesAndOptions.Basic.v20260907.TradingSession`
- OrderEntry `NseIndia.NseFo.OrderEntry.Nnf.v9.50`, session `NseIndia.Nnf`
- OrderEntry `NseIndia.NseFo.OrderEntry.NnfDirect.v9.50.Basic`, session `NseIndia.Nnf`
- Feed `NseIndia.NseFo.Mtbt.Tbt.v7.1`

## Gateway

`NseFo.Gateway.bf` reads a client's packets in `NseIndia.NseFo.OrderEntry.Nnf.v9.50` and writes each request the venue's transforms name as one of the venue's own messages, which is what the market reads. It follows the session the venue's chart states, so a request is admitted only where that chart receives one.

What was settled when the program was written rather than asked while it ran:

- timestamp is when the sequencer took the message, and a program reading one file and writing another has no clock and is given no time by the request, so it is written as 09:15 on 2 January 2026, 5:30 ahead of UTC, the venue's open on a day chosen for its published runs rather than read from anything
- sequence is a message's place in the order the engine is sent them, which the venue's sequencer states; with one gateway and nothing between it and the engine, this counts them itself, from one
- the session is Nse Nnf: a connection opens in NotSignedOn, and a request is admitted only while it rests in SignedOn, which is where the chart receives the other end's own data. A login moves the connection as the chart says an accepted one does; whether to accept it is the session program's to say and was settled there
- it remembers the first 16 orders of a connection by the reference each came with, because a tape cannot grow; an order admitted after those is still admitted and numbered, and a later cancel naming it finds nothing

What the venue declares of its order entry that this program does not run, and why:

- nnf_order_entry: order_entry_request_message has no field fields.order_entry_body.st_order_flags.ioc where a program can find it
- nnf_order_modification: it replaces an order, which needs what the order it replaces has executed and the side and display it was entered with, and the first of those is the engine's to say
- the 6 responses it declares: each answers a client from an event of the engine and what the gateway remembers of the order, and a program reading one stream and writing one has the client's requests to read and the engine to write to, and neither the engine's events nor the client the other way round

No run is published for it. crossing: the order entry binds no request that admits an order

## Market

`NseFo.Market.bf` reads the internal order stream Nse Futures and Options Basic declares — `NseIndia.NseFo.BasicMatchingEngine.Ipc.v2026.Basic` — holds a book of price levels on each side, matches them whenever they cross, and writes the venue's own messages back out.

What was settled when the program was written rather than asked while it ran:

- the book holds the 32 prices from 9984 to 10015, which is the band of the declared reference 10000; a price outside it is refused
- a refusal for a limit of this engine's own - a price outside the band, a side that remembers no more orders, a cancel naming no order it holds - is written with the venue's reason for Phase, because every reason the protocol states is marked for something else and it states none for anything else: a stated simplification, and the nearest of the venue's words rather than one of its own
- a level holds one summed quantity and remembers the identifier of the last order to rest there, so orders sharing a price are not held apart; the symbol is read and reported but not held, so one security is traded
- packet.message.messagedata.orderrestedmessage.timestamp; packet.message.messagedata.trademessage.timestamp: marked SendTime; which asks whoever sends the message to stamp it from a clock; Brainfuck reads bytes and has no clock; so each published event carries the arriving order's timestamp instead: the time it was caused rather than the time it was sent
- the day is Nse Futures and Options Basic, in the phases Continuous; it starts in Continuous; the chart states no change of phase, so it stays there and nothing asks it to move
- the chart answers a replace by crossing it, and it does: the order replaced is found by its identifier and taken back without a word, and the replacement goes into the book as an arriving order does, behind whatever already rests at its price, reported as the venue's own replace under both numbers rather than as an order resting: ahead of its first fill and said to have traded, where it trades as it arrives - that fill naming the order replaced, and what is left of it then said resting as any order's is - and as it rests and said not to have traded, where it trades nothing
- an order living IOC, and one at the market, trades what it crosses as it arrives, and what is left of it is taken back out of the book and said eliminated, never rested. A market order stands at the far end of the band for its side while it trades, so it reaches every price the book holds, and is said with no price, as it came. A replace is taken as a Day order at the price it names, whatever it says of how long it lives, so one at the market is refused for a price outside the band
- each side remembers its resting orders one by one, oldest first, and 16 of them: a trade is made with the oldest order at the best price and names it, a cancel takes back the one order it names and leaves the rest of its price where it was, and an order arriving at a side that already holds 16 is refused rather than rested where it could not be found again
- the chart answers a cancel by taking the order out of the book, and it does: each side's remembered orders are walked for that identifier, and what is left of that one order comes off its price. Whatever else rests at the price stays

Each run below is published as a `.frame` of the orders put to it and a `.wrote` of what the market published, and each was held to the parser and to a reference book in C# before it was published:

| Run | Orders | Trades | Refused |
| --- | ---: | ---: | ---: |
| `crossing` | 5 | 2 | 1 |
| `cancelling` | 2 | 0 | 1 |
| `sharing` | 4 | 2 | 0 |
| `eliminating` | 5 | 2 | 0 |
| `day` | 7 | 4 | 0 |
| `replacing` | 4 | 1 | 0 |

## Feeds

`NseFo.Mtbt.Feed.bf` reads the venue's own events and writes each one the venue's transforms name as a packet of `NseIndia.NseFo.Mtbt.Tbt.v7.1`, one message to a packet. It writes 7 of the 7 events the venue declares for this feed.

What was settled when the program was written rather than asked while it ran:

- packet.message.payload.newordermessage.timestamp counts from Dos in Asia/Kolkata, which has kept one offset from 1970 to the end of 2099, so a time is moved there by adding -315513000000000000 nanoseconds
- packet.message.payload.ordermodificationmessage.timestamp counts from Dos in Asia/Kolkata, which has kept one offset from 1970 to the end of 2099, so a time is moved there by adding -315513000000000000 nanoseconds
- packet.message.payload.ordercancellationmessage.timestamp counts from Dos in Asia/Kolkata, which has kept one offset from 1970 to the end of 2099, so a time is moved there by adding -315513000000000000 nanoseconds
- packet.message.payload.trademessage.timestamp counts from Dos in Asia/Kolkata, which has kept one offset from 1970 to the end of 2099, so a time is moved there by adding -315513000000000000 nanoseconds

Each run is what the market wrote for the run of the same name, and the packets this wrote for it:

| Run | Packets |
| --- | ---: |
| `crossing` | 6 |
| `cancelling` | 3 |
| `sharing` | 7 |
| `eliminating` | 9 |
| `day` | 12 |
| `replacing` | 4 |

## Session

`NseFo.Nnf.bf` runs the chart `NseIndia.Nnf` over `NseIndia.NseFo.OrderEntry.Nnf.v9.50`: it reads the other end's packets from standard input, holds a state, and writes the answers the chart says to write.

What was settled when the program was written rather than asked while it ran:

- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks

Transitions of the chart no program with one input and one output can run, because a Request, a Handler or an Ask has nowhere to put a question and nobody to ask it of:

- Request.Message answers something that is not bytes, so no program with one input and one output can reach it
- Request.Logout answers something that is not bytes, so no program with one input and one output can reach it
- nothing dispatches to 'Client Message', so Receive.Payload.Application arrives as a packet this state has no arm for, and is read and dropped like any other
- entering Authenticating: Send Ask.Login goes somewhere that is not the wire

One run per transition of the chart, named for the state it rests in and the packet that arrives. A run the session answers nothing to is published too, with an empty answer, because half of what a session does is decline to answer:

| Run | Packets answered |
| --- | ---: |
| `NotSignedOn.LoginRequest` | 1 |
| `SignedOn.SessionLogout` | 1 |
| `SignedOn.SessionHeartbeat` | 1 |

`NseFo.NnfDirect.bf` runs the chart `NseIndia.Nnf` over `NseIndia.NseFo.OrderEntry.NnfDirect.v9.50.Basic`: it reads the other end's packets from standard input, holds a state, and writes the answers the chart says to write.

What was settled when the program was written rather than asked while it ran:

- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks

Transitions of the chart no program with one input and one output can run, because a Request, a Handler or an Ask has nowhere to put a question and nobody to ask it of:

- Request.Message answers something that is not bytes, so no program with one input and one output can reach it
- Request.Logout answers something that is not bytes, so no program with one input and one output can reach it
- nothing dispatches to 'Client Direct Packet', so Receive.Payload.Application arrives as a packet this state has no arm for, and is read and dropped like any other
- entering Authenticating: Send Ask.Login goes somewhere that is not the wire

One run per transition of the chart, named for the state it rests in and the packet that arrives. A run the session answers nothing to is published too, with an empty answer, because half of what a session does is decline to answer:

| Run | Packets answered |
| --- | ---: |
| `NotSignedOn.LoginRequest` | 1 |
| `SignedOn.SessionLogout` | 1 |
| `SignedOn.SessionHeartbeat` | 1 |

## Files

| Program | What it is | Runs published |
| --- | --- | ---: |
| `NseFo.Nnf.bf` | the venue's handshake | 3 |
| `NseFo.NnfDirect.bf` | the venue's handshake | 3 |
| `NseFo.Gateway.bf` | the venue's order entry, under its session chart | 0 |
| `NseFo.Market.bf` | the venue's book and the matching over it | 6 |
| `NseFo.Mtbt.Feed.bf` | the venue's Mtbt feed | 6 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `check.py` runs. A market also publishes a `.messages.json`, which is what it reads and writes flattened out of its model — that is what lets `run.py` build an order of your own rather than only replay what shipped.

## What the programs are made of

| Program | `+` | `-` | `<` | `>` | `[` | `]` | `.` | `,` | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `NseFo.Nnf.bf` | 2,696 | 1,158 | 2,933 | 2,946 | 718 | 718 | 283 | 99 | 11,551 |
| `NseFo.NnfDirect.bf` | 2,735 | 1,197 | 2,927 | 2,940 | 718 | 718 | 289 | 67 | 11,591 |
| `NseFo.Gateway.bf` | 8,411 | 13,844 | 244,489 | 244,537 | 15,679 | 15,679 | 27 | 194 | 542,860 |
| `NseFo.Market.bf` | 559,504 | 161,885 | 18,749,316 | 18,750,216 | 186,606 | 186,606 | 521 | 153 | 38,594,807 |
| `NseFo.Mtbt.Feed.bf` | 46,074 | 39,521 | 543,315 | 543,745 | 30,518 | 30,518 | 273 | 221 | 1,234,185 |

## Running

Put a run of your own orders to the market and read back what it published, field by field:

```
python3 run.py brainfuck/exchanges/nsefo/NseFo.Market.bf to Continuous , buy 1 7@9995 , sell 2 4@9995
```
Or replay a run that shipped with it:

```
python3 run.py brainfuck/exchanges/nsefo/NseFo.Market.bf --frame brainfuck/exchanges/nsefo/runs/market/crossing.frame
```
A session is replayed rather than driven, because what it answers is decided by its chart and the packet that arrives:

```
bf brainfuck/exchanges/nsefo/NseFo.Nnf.bf < frame.bin
```
Any interpreter will do that holds to the dialect these are generated for, which `brainfuck/dialect.bf` will ask yours about.

