# Investors Exchange Equities Basic

The programs generated from what Investors Exchange Equities Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `brainfuck/protocols`; what is here is this venue's — the handshake it declares, and the book its own reference price bands.

## The venue, end to end

A venue is declared as components that talk through one internal protocol, and each of them is a program here. Each reads its input and writes its output, so they join with a pipe: what one writes is what the next reads.

| Program | Reads | Writes | What happens |
| --- | --- | --- | --- |
| `IexEquities.Gateway.bf` | `Iex.IexEquities.OrderEntry.Fix.v3.12` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | a client's requests become the venue's own orders, under the session chart |
| `IexEquities.Market.bf` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | the venue's own orders become its own events, by the trading chart |
| `IexEquities.Responder.bf` | `Iex.IexEquities.OrderEntry.Fix.v3.12` then `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.OrderEntry.Fix.v3.12` | the client's requests and the venue's own events become the client's answers, by the transforms |
| `IexEquities.DeepPlus.Feed.bf` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.DeepPlus.IexTp.v1.05` | the venue's own events become market data, by the transforms |

**To watch it happen**, from the root of the repository:

```
python3 demo.py IexEquities
```
That runs every program in the table on the venue's `day` run and says in words what each read and wrote, step by step, with the book drawn after every step that changed it. Nothing it shows was recorded: each program is run there and then, by the interpreter `check.py` carries, and what it wrote is held to what is published for the run. It takes some tens of seconds, nearly all of it the market.

From the root of the repository, one published run through all of it - `xxd` turns the hexadecimal of a published frame into bytes and back:

```
xxd -r -p < brainfuck/exchanges/iexequities/runs/gateway/crossing.frame \
  | bf brainfuck/exchanges/iexequities/IexEquities.Gateway.bf \
  | bf brainfuck/exchanges/iexequities/IexEquities.Market.bf \
  | bf brainfuck/exchanges/iexequities/IexEquities.DeepPlus.Feed.bf \
  | xxd -p
```
Every such join is stated in `manifest.json` at the root, as two files that hold the same bytes - what one program wrote and what the next was given - and `python3 check.py` holds each pair to it.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026`
- Engine `Iex.IexEquities.Equities.Basic.TradingSession`
- OrderEntry `Iex.IexEquities.OrderEntry.Fix.v3.12`, session `Fix`
- Feed `Iex.IexEquities.DeepPlus.IexTp.v1.05`

## Gateway

`IexEquities.Gateway.bf` reads a client's packets in `Iex.IexEquities.OrderEntry.Fix.v3.12` and writes each request the venue's transforms name as one of the venue's own messages, which is what the market reads. It follows the session the venue's chart states, so a request is admitted only where that chart receives one.

What was settled when the program was written rather than asked while it ran:

- timestamp is when the sequencer took the message, and a program reading one file and writing another has no clock and is given no time by the request, so it is written as 09:30 on 2 January 2026, 5:00 behind UTC, the venue's open on a day chosen for its published runs rather than read from anything
- sequence is a message's place in the order the engine is sent them, which the venue's sequencer states; with one gateway and nothing between it and the engine, this counts them itself, from one
- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks
- the session is Fix: a connection opens in NotLoggedOn, and a message is admitted only while it rests in InStep, which is where the chart receives the other end's own data. A logon moves the connection as the chart says an accepted one does
- a message's fields are read by their tags in whatever order the client writes them, and every tag no transform names is read past; a message is acted on once its CheckSum is read
- it remembers the first 16 orders of a connection by the reference each came with, because a tape cannot grow; an order admitted after those is still admitted and numbered, and a later cancel naming it finds nothing

What the venue declares of its order entry that this program does not run, and why:

- fix_replace_order: it replaces an order, which needs what the order it replaces has executed, and that is the engine's to say
- the 16 responses it declares: each answers a client from an event of the engine, in FIX, and a program reading one stream and writing one has the client's messages to read and the engine to write to
- Receive names no single FIX message by one MsgType character, so nothing waits for it

Each run is a client's packets and what the gateway wrote for them. A run nobody logged in for is published with nothing written, because declining is half of what a gate does:

| Run | Requests | Bytes written |
| --- | ---: | ---: |
| `crossing` | 3 | 150 |
| `cancelling` | 3 | 135 |
| `unadmitted` | 3 | 0 |
| `day` | 8 | 385 |
| `immediate` | 3 | 150 |

## Market

`IexEquities.Market.bf` reads the internal order stream Investors Exchange Equities Basic declares — `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` — holds a book of price levels on each side, matches them whenever they cross, and writes the venue's own messages back out.

What was settled when the program was written rather than asked while it ran:

- the book holds the 32 prices from 9984 to 10015, which is the band of the declared reference 10000; a price outside it is refused
- a refusal for a limit of this engine's own - a price outside the band, a side that remembers no more orders, a cancel naming no order it holds - is written with the venue's reason for Phase, because every reason the protocol states is marked for something else and it states none for anything else: a stated simplification, and the nearest of the venue's words rather than one of its own
- a level holds one summed quantity and remembers the identifier of the last order to rest there, so orders sharing a price are not held apart; the symbol is read and reported but not held, so one security is traded
- packet.message.messagedata.orderrestedmessage.timestamp; packet.message.messagedata.trademessage.timestamp: marked SendTime; which asks whoever sends the message to stamp it from a clock; Brainfuck reads bytes and has no clock; so each published event carries the arriving order's timestamp instead: the time it was caused rather than the time it was sent
- the day is Iex Equities Basic, in the phases Continuous; it starts in Continuous; the chart states no change of phase, so it stays there and nothing asks it to move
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
| `eliminating` | 4 | 1 | 0 |
| `day` | 7 | 4 | 0 |
| `replacing` | 4 | 1 | 0 |
| `entered-crossing` | 3 | 1 | 0 |
| `entered-cancelling` | 3 | 0 | 0 |
| `entered-day` | 8 | 4 | 0 |
| `entered-immediate` | 3 | 1 | 0 |

## Responder

`IexEquities.Responder.bf` writes what a client is told of its orders, in `Iex.IexEquities.OrderEntry.Fix.v3.12`: each event of the engine's that the venue's transforms declare a report for, as that FIX execution report, framed, numbered and summed as the venue's session sends a message. A report is written from two things at once - the engine's event, and what the client entered of the order it is about - and a program reads one input, so its input is the two joined: the client's messages exactly as the gateway read them, a byte of nought, which no FIX message holds, and then the venue's own events exactly as the market wrote them. Nothing is written for the messages themselves. They are read to remember each order entered, numbered as the gateway numbers them, which is how an event naming an order by its number finds what the client called it and whatever else of what it entered the report carries back.

What was settled when the program was written rather than asked while it ran:

- TransactTime is when a report is sent where the engine's event does not say, and is the venue's open, as when every message says it was sent is
- it reads the client's FIX messages first and the engine's events after them, in one input: a byte of nought, which no FIX message holds, is where the messages end, and everything after it is the engine's
- nothing is written for the messages themselves: every report is written after the last of them, in the order the engine said what it reports
- the first report goes out under MsgSeqNum 2, the session beside this having answered the client's logon under 1, and each after it under the next; a client drawing more from its session than that one answer would be told a number higher, which a program apart from the session cannot know
- every report says it was sent at the venue's open on the day its runs are said to happen, since a program reading one stream and writing one has no clock
- every price the engine trades at is taken to be no less than nought, and what it executes of an order to be no more than the order was entered for
- an average price is kept to four places past the price's own and the rest let go, as the venue's gateway states it
- a cancel's own reference is the one the first cancel naming the order was sent under, and the order's own where the engine took it away unasked
- a field carried back from the client is kept to 20 characters, 21 of a time and one of a code, and a longer one is reported as far as that
- when an event happened is reckoned a date for any time from the first of March 2000 to the end of February 2100
- it remembers the first 16 orders of a connection, as the gateway beside it does and because a tape cannot grow; an event naming a later order is read and not answered

What the venue declares of its answers that this program does not write, and why:

- fix_invalid_clordid: the gateway beside this hands every order on, and turns none away as it arrives
- fix_invalid_quantity: the gateway beside this hands every order on, and turns none away as it arrives
- fix_invalid_side: the gateway beside this hands every order on, and turns none away as it arrives
- fix_invalid_symbol: the gateway beside this hands every order on, and turns none away as it arrives
- fix_invalid_price: the gateway beside this hands every order on, and turns none away as it arrives
- fix_replaced: it is of one order replacing another, and the gateway beside this takes no replace
- fix_cancel_unknown: it answers a request naming an order that is not open, which the gateway beside this hands on or passes over without saying so
- fix_cancel_too_late: it answers a request naming an order that is not open, which the gateway beside this hands on or passes over without saying so
- fix_replace_unknown: it answers a request naming an order that is not open, which the gateway beside this hands on or passes over without saying so
- fix_replace_too_late: it answers a request naming an order that is not open, which the gateway beside this hands on or passes over without saying so
- fix_replace_unmatched: it answers OrderCancelReplaceRequest, and only what was entered of an order is kept
- fix_unhandled_message: it answers a message no request maps, which the gateway beside this reads past

Each run is the gateway's run of the same name and what the market wrote for it, joined, and the answers this wrote:

| Run | Bytes of requests | Bytes of events | Answers | Bytes written |
| --- | ---: | ---: | ---: | ---: |
| `crossing` | 591 | 264 | 5 | 1,009 |
| `cancelling` | 579 | 161 | 3 | 570 |
| `day` | 1,320 | 668 | 16 | 3,427 |
| `immediate` | 596 | 256 | 6 | 1,206 |

From the root of the repository, the same join made by hand - the client's requests, the byte of nought, and what the gateway and the market make of those requests:

```
xxd -r -p < brainfuck/exchanges/iexequities/runs/gateway/crossing.frame > requests
( cat requests; printf '\0'; bf brainfuck/exchanges/iexequities/IexEquities.Gateway.bf < requests | bf brainfuck/exchanges/iexequities/IexEquities.Market.bf ) \
  | bf brainfuck/exchanges/iexequities/IexEquities.Responder.bf | xxd -p
```
## Feeds

`IexEquities.DeepPlus.Feed.bf` reads the venue's own events and writes each one the venue's transforms name as a packet of `Iex.IexEquities.DeepPlus.IexTp.v1.05`, one message to a packet. It writes 9 of the 14 events the venue declares for this feed.

What was settled when the program was written rather than asked while it ran:

- packet.iextpheader.sessionid names the session, and the venue declares none for it, so it is written as nothing
- packet.iextpheader.sendtime asks when the packet was sent, and a program reading one file and writing another has no clock, so it carries the time of the event it publishes

Events the venue declares for it that the program does not write, and why:

- deepplus_security_directory: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_short_sale_price_test_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_operational_halt_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_trading_status: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_retail_liquidity_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not

Each run is what the market wrote for the run of the same name, and the packets this wrote for it:

| Run | Packets |
| --- | ---: |
| `crossing` | 5 |
| `cancelling` | 3 |
| `sharing` | 6 |
| `eliminating` | 3 |
| `day` | 10 |
| `replacing` | 6 |
| `entered-crossing` | 4 |
| `entered-cancelling` | 3 |
| `entered-day` | 10 |
| `entered-immediate` | 3 |

## Session

`IexEquities.Fix.bf` runs the chart `Iex.IexEquities.Fix` over `Iex.IexEquities.OrderEntry.Fix.v3.12`: it reads the other end's FIX messages from standard input, holds a state, and writes the answers the chart says to write.

What was settled when the program was written rather than asked while it ran:

- Sent keeps what this side sends when a service asks it to send something, and nothing asks: so it is always empty, and a resend is answered with one gap fill for the whole run asked for, as the chart says a number it did not keep is
- CompId, who this side is, is 'IEXG': the comp id the venue declares its order entry under
- every message this side sends says it was sent at the venue's open on the day its runs are said to happen, since a program reading one stream and writing one has no clock
- no timer the chart starts ever fires: a program reading one stream and writing one has no clock, so it sends no heartbeat after a silence, tests no quiet client and waits for no answer
- Authenticating: Ask.Login is answered as a handler accepting it, since a program has nobody to ask, so every login is accepted: which of the chart's accepting answers is taken is still weighed by its guards, as it arrives

Transitions of the chart no program with one input and one output can run, because a Request, a Handler or an Ask has nowhere to put a question and nobody to ask it of:

- Request.ResumeFrom answers something that is not bytes, so no program with one input and one output can reach it
- Request.Dropped answers something that is not bytes, so no program with one input and one output can reach it
- Timer.Heartbeat answers something that is not bytes, so no program with one input and one output can reach it
- Request.Message answers something that is not bytes, so no program with one input and one output can reach it
- Timer.Silence answers something that is not bytes, so no program with one input and one output can reach it
- Timer.Unanswered answers something that is not bytes, so no program with one input and one output can reach it
- Request.Logout answers something that is not bytes, so no program with one input and one output can reach it
- Timer.LogoutUnanswered answers something that is not bytes, so no program with one input and one output can reach it
- Request.Reconnect answers something that is not bytes, so no program with one input and one output can reach it
- Handler.Login.Refused is never taken, since nobody is asked who could refuse
- Handler.Message hands what arrived to the service behind the session, and a program writing one stream has no service to hand it to: it is answered as the chart says and handed to nobody
- Handler.Logout hands what arrived to the service behind the session, and a program writing one stream has no service to hand it to: it is answered as the chart says and handed to nobody

One run per way the chart answers in each state a run can reach, named for the state and the transitions the last message takes, each held message for message to the chart run in C#. A run the session answers nothing to is published too, because half of what a session does is decline to answer:

| Run | Messages written |
| --- | ---: |
| `NotLoggedOn.LoginRequest.LoginAccepted` | 1 |
| `NotLoggedOn.LoginRequestTargetNotEqual` | 1 |
| `NotLoggedOn.LoginRequest.LoginAcceptedSequenceNumberGreater` | 2 |
| `NotLoggedOn.LoginRequest.LoginAcceptedSequenceNumberLess` | 1 |
| `NotLoggedOn.Receive` | 0 |
| `InStep.LoginRequest` | 2 |
| `InStep.ReceiveSequenceNumberGreater` | 2 |
| `InStep.ReceiveSequenceNumberLess` | 2 |
| `InStep.ReceiveSequenceNumberLessPossibleDuplicateEqual` | 1 |
| `InStep.SessionHeartbeat` | 1 |
| `InStep.SessionTestRequest` | 2 |
| `InStep.SessionResend` | 2 |
| `InStep.SessionReject` | 1 |
| `InStep.SessionResetGapFillEqual` | 1 |
| `InStep.SessionReset` | 1 |
| `InStep.SessionLogout` | 2 |
| `InStep.PayloadApplication` | 1 |
| `Behind.LoginRequest` | 3 |
| `Behind.ReceiveSequenceNumberGreater` | 2 |
| `Behind.ReceiveSequenceNumberLess` | 3 |
| `Behind.ReceiveSequenceNumberLessPossibleDuplicateEqual` | 2 |
| `Behind.SessionHeartbeat` | 2 |
| `Behind.SessionTestRequest` | 3 |
| `Behind.SessionResend` | 3 |
| `Behind.SessionReject` | 2 |
| `Behind.SessionReset` | 2 |
| `Behind.SessionLogout` | 3 |
| `Behind.PayloadApplication` | 2 |

## Files

| Program | What it is | Runs published |
| --- | --- | ---: |
| `IexEquities.Fix.bf` | the venue's handshake | 28 |
| `IexEquities.Gateway.bf` | the venue's order entry, under its session chart | 5 |
| `IexEquities.Market.bf` | the venue's book and the matching over it | 10 |
| `IexEquities.DeepPlus.Feed.bf` | the venue's DeepPlus feed | 10 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `check.py` runs. A market also publishes a `.messages.json`, which is what it reads and writes flattened out of its model — that is what lets `run.py` build an order of your own rather than only replay what shipped.

## What the programs are made of

| Program | `+` | `-` | `<` | `>` | `[` | `]` | `.` | `,` | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `IexEquities.Fix.bf` | 159,069 | 162,273 | 2,362,122 | 2,362,143 | 168,472 | 168,472 | 2,215 | 132 | 5,384,898 |
| `IexEquities.Gateway.bf` | 40,803 | 40,576 | 1,398,708 | 1,398,729 | 43,312 | 43,312 | 120 | 107 | 2,965,667 |
| `IexEquities.Market.bf` | 558,554 | 161,480 | 18,494,596 | 18,495,500 | 186,162 | 186,162 | 466 | 151 | 38,083,071 |
| `IexEquities.Responder.bf` | 150,423 | 139,278 | 2,923,890 | 2,924,006 | 111,351 | 111,351 | 807 | 427 | 6,361,533 |
| `IexEquities.DeepPlus.Feed.bf` | 12,519 | 14,608 | 140,296 | 140,314 | 16,311 | 16,311 | 612 | 207 | 341,178 |

## Running

Put a run of your own orders to the market and read back what it published, field by field:

```
python3 run.py brainfuck/exchanges/iexequities/IexEquities.Market.bf to Continuous , buy 1 7@9995 , sell 2 4@9995
```
Or replay a run that shipped with it:

```
python3 run.py brainfuck/exchanges/iexequities/IexEquities.Market.bf --frame brainfuck/exchanges/iexequities/runs/market/crossing.frame
```
A session is replayed rather than driven, because what it answers is decided by its chart and the packet that arrives:

```
bf brainfuck/exchanges/iexequities/IexEquities.Fix.bf < frame.bin
```
Any interpreter will do that holds to the dialect these are generated for, which `brainfuck/dialect.bf` will ask yours about.

