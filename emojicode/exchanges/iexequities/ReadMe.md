# Investors Exchange Equities Basic

The Emojicode programs generated from what Investors Exchange Equities Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `emojicode/protocols`; what is here is this venue's own — the handshake it declares, and the book over its own internal order stream.

The same venue's programs in the repository's other language sit at the same path under that language's directory. They are not these with the emoji changed: each was generated from the models by its own backend, and the two do not come to the same program. Where they agree, what they agree on is the model.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026`
- Engine `Iex.IexEquities.Equities.Basic.TradingSession`
- OrderEntry `Iex.IexEquities.OrderEntry.Fix.v3.12`, session `Fix`
- Feed `Iex.IexEquities.DeepPlus.IexTp.v1.05`

## The venue, end to end

A venue is declared as components that talk through one internal protocol, and each of them is a program here. Each reads one file and writes another, so they join by a file: what one is told to write is what the next is told to read.

| Program | Reads | Writes | What happens |
| --- | --- | --- | --- |
| `IexEquities.Gateway.emojic` | `Iex.IexEquities.OrderEntry.Fix.v3.12` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | a client's requests become the venue's own orders, under the session chart |
| `IexEquities.Market.emojic` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | the venue's own orders become its own events, by the trading chart |
| `IexEquities.Responder.emojic` | `Iex.IexEquities.OrderEntry.Fix.v3.12` then `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.OrderEntry.Fix.v3.12` | the client's requests and the venue's own events become the client's answers, by the transforms |
| `IexEquities.DeepPlus.Feed.emojic` | `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` | `Iex.IexEquities.DeepPlus.IexTp.v1.05` | the venue's own events become market data, by the transforms |

From the root of the repository, one published run through all of it. The compiler wants its packages in the directory it is run from, and a published frame is hexadecimal, so it is turned back into bytes first and what comes out of the last program is held to the run published beside it:

```
cd emojicode/exchanges/iexequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec IexEquities.Gateway.emojic
emojicodec IexEquities.Market.emojic
emojicodec IexEquities.DeepPlus.Feed.emojic
xxd -r -p < runs/gateway/crossing.frame > requests.bin
./IexEquities.Gateway requests.bin orders.bin
./IexEquities.Market orders.bin events.bin
./IexEquities.DeepPlus.Feed events.bin packets.bin
xxd -r -p < runs/deepplus.feed/entered-crossing.wrote > want.bin
cmp want.bin packets.bin
```
Every such join is stated in `manifest.json` at the root, as two files that hold the same bytes - what one program should write and what the next is given - and `python3 check.py` holds each pair to it.

## Gateway

`IexEquities.Gateway.emojic` reads a client's packets in `Iex.IexEquities.OrderEntry.Fix.v3.12` and writes each request the venue's transforms name as one of the venue's own messages, which is what the market reads. It follows the session the venue's chart states, so a request is admitted only where that chart receives one.

What was settled when the program was written rather than asked while it ran:

- timestamp is when the sequencer took the message, and a program reading one file and writing another has no clock and is given no time by the request, so it is written as 09:30 on 2 January 2026, 5:00 behind UTC, the venue's open on a day chosen for its published runs rather than read from anything
- sequence is a message's place in the order the engine is sent them, which the venue's sequencer states; with one gateway and nothing between it and the engine, this counts them itself, from one
- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks
- the session is Fix: a connection opens in NotLoggedOn, and a message is admitted only while it rests in InStep, which is where the chart receives the other end's own data. A logon moves the connection as the chart says an accepted one does
- a message's fields are read by their tags in whatever order the client writes them, and every tag no transform names is read past; a message is acted on once its CheckSum is read

What the venue declares of its order entry that this program does not run, and why:

- fix_replace_order: it replaces an order, which needs what the order it replaces has executed, and that is the engine's to say
- the 16 responses it declares: each answers a client from an event of the engine, in FIX, and a program reading one stream and writing one has the client's messages to read and the engine to write to
- Receive names no single FIX message by one MsgType character, so nothing waits for it

Each run is a client's packets and what the gateway should write for them. A run nobody logged in for is published with nothing to write, because declining is half of what a gate does:

| Run | Requests | Bytes written |
| --- | ---: | ---: |
| `IexEquities.Gateway.crossing` | 3 | 150 |
| `IexEquities.Gateway.cancelling` | 3 | 135 |
| `IexEquities.Gateway.unadmitted` | 3 | 0 |
| `IexEquities.Gateway.day` | 8 | 385 |
| `IexEquities.Gateway.immediate` | 3 | 150 |

## Market

`IexEquities.Market.emojic` reads the internal order stream Investors Exchange Equities Basic declares — `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026` — holds a book of price levels on each side, matches them whenever they cross, and writes the venue's own messages back out. It runs the `Iex Equities Basic` day, and stamps every message it publishes with the security that day is declared for.

**Its book holds whatever price arrives.** A level is reached by its price rather than by an index into a tape, so nothing here is banded around a declared reference and no order is refused for being far from one. What this market does refuse, it refuses because the day it runs says to.

What was settled when the program was written rather than asked while it ran:

- the day is Iex Equities Basic, in the phases Continuous; it starts in Continuous
- an order is a quantity at a price: the book holds whatever price arrives, because a list reaches a level by value and not by an index that has to fit in a byte

Each run below is published as a `.frame` of the orders put to it and a `.wrote` of what the market published. Each was held to the C# parser on both halves, and to a second book in C# that must agree on every trade, before it was published:

| Run | Orders | Trades | Refused |
| --- | ---: | ---: | ---: |
| `IexEquities.Market.crossing` | 3 | 1 | 0 |
| `IexEquities.Market.sweeping` | 3 | 2 | 0 |
| `IexEquities.Market.selling` | 2 | 1 | 0 |
| `IexEquities.Market.cancelling` | 2 | 0 | 0 |
| `IexEquities.Market.day` | 7 | 4 | 0 |
| `IexEquities.Market.replacing` | 6 | 2 | 0 |
| `IexEquities.Market.eliminating` | 4 | 1 | 0 |
| `IexEquities.Market.entered-crossing` | 3 | 1 | 0 |
| `IexEquities.Market.entered-cancelling` | 2 | 0 | 0 |
| `IexEquities.Market.entered-day` | 7 | 4 | 0 |
| `IexEquities.Market.entered-immediate` | 3 | 1 | 0 |

## Responder

`IexEquities.Responder.emojic` writes what a client is told of its orders, in `Iex.IexEquities.OrderEntry.Fix.v3.12`: each event of the engine's that the venue's transforms declare a report for, as that FIX execution report, framed, numbered and summed as the venue's session sends a message. A report is written from two things at once - the engine's event, and what the client entered of the order it is about - and a program reads one file, so its input is the two joined: the client's messages exactly as the gateway read them, a byte of nought, which no FIX message holds, and then the venue's own events exactly as the market wrote them. Nothing is written for the messages themselves. They are read to remember where each order was entered, numbered as the gateway numbers them, which is how an event naming an order by its number finds what the client called it and whatever else of what it entered the report carries back.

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
- what the executions of an order come to is held in one 64-bit number, their prices as whole numbers of the smallest the engine states, and more than one holds is past what this reports truly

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

Each run is the gateway's run of the same name and what the market should write for it, joined, and the answers this should write. Each was cut into its messages, and each of those held to the length and the checksum it states, before it was published:

| Run | Bytes of requests | Bytes of events | Answers | Bytes written |
| --- | ---: | ---: | ---: | ---: |
| `crossing` | 591 | 264 | 5 | 1,009 |
| `cancelling` | 579 | 161 | 3 | 570 |
| `day` | 1,320 | 668 | 16 | 3,427 |
| `immediate` | 596 | 256 | 6 | 1,206 |

From the root of the repository, the same join made by hand - the client's requests, the byte of nought, and what the gateway and the market make of those requests - and what the responder writes for it held to the run published beside it:

```
cd emojicode/exchanges/iexequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec IexEquities.Gateway.emojic
emojicodec IexEquities.Market.emojic
emojicodec IexEquities.Responder.emojic
xxd -r -p < runs/gateway/crossing.frame > requests.bin
./IexEquities.Gateway requests.bin orders.bin
./IexEquities.Market orders.bin events.bin
( cat requests.bin; printf '\0'; cat events.bin ) > joined.bin
./IexEquities.Responder joined.bin answers.bin
xxd -r -p < runs/responder/crossing.wrote > want.bin
cmp want.bin answers.bin
```
## Feeds

`IexEquities.DeepPlus.Feed.emojic` reads the venue's own events and writes each one the venue's transforms name as a packet of `Iex.IexEquities.DeepPlus.IexTp.v1.05`, one message to a packet. It writes 9 of the 14 events the venue declares for this feed.

What was settled when the program was written rather than asked while it ran:

- packet.iextpheader.sessionid names the session, and the venue declares none for it, so it is written as nothing
- packet.iextpheader.sendtime asks when the packet was sent, and a program reading one file and writing another has no clock, so it carries the time of the event it publishes

Events the venue declares for it that the program does not write, and why:

- deepplus_security_directory: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_short_sale_price_test_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_operational_halt_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_trading_status: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not
- deepplus_retail_liquidity_spin: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not

Each run is what the market should write for the run of the same name, and the packets this should write for it:

| Run | Packets |
| --- | ---: |
| `IexEquities.DeepPlus.Feed.crossing` | 4 |
| `IexEquities.DeepPlus.Feed.sweeping` | 5 |
| `IexEquities.DeepPlus.Feed.selling` | 2 |
| `IexEquities.DeepPlus.Feed.cancelling` | 3 |
| `IexEquities.DeepPlus.Feed.day` | 10 |
| `IexEquities.DeepPlus.Feed.replacing` | 10 |
| `IexEquities.DeepPlus.Feed.eliminating` | 3 |
| `IexEquities.DeepPlus.Feed.entered-crossing` | 4 |
| `IexEquities.DeepPlus.Feed.entered-cancelling` | 3 |
| `IexEquities.DeepPlus.Feed.entered-day` | 10 |
| `IexEquities.DeepPlus.Feed.entered-immediate` | 3 |

## Session

`IexEquities.Fix.emojic` runs the chart `Iex.IexEquities.Fix` over `Iex.IexEquities.OrderEntry.Fix.v3.12`: it reads the other end's FIX messages out of the file named by its first argument, holds the state the connection is in and the data the chart says it keeps, and writes the venue's own answers to the file named by its second.

**It reads the message that arrived.** A reply field can be filled from a field of the message that asked for it, and a guard can be run on one — so where the chart tells two answers apart by what the other end asked for, the program runs that guard rather than having it settled before it started. The runs below are named for the way each one takes, so a chart that states more than one way of answering a message publishes a run for each.

What was settled when the program was written rather than asked while it ran:

- Sent keeps what this side sends when a service asks it to send something, and nothing asks: so it is always empty, and a resend is answered with one gap fill for the whole run asked for, as the chart says a number it did not keep is
- CompId, who this side is, is 'IEXG': the comp id the venue declares its order entry under
- every message this side sends says it was sent at the venue's open on the day its runs are said to happen, since a program reading one stream and writing one has no clock
- no timer the chart starts ever fires: a program reading one stream and writing one has no clock, so it sends no heartbeat after a silence, tests no quiet client and waits for no answer
- Authenticating: Ask.Login is answered as a handler accepting it, since a program has nobody to ask, so every login is accepted: which of the chart's accepting answers is taken is still weighed by its guards, as it arrives

Transitions of the chart no program reading one file and writing another can run, because a Request, an Ask, a Handler or a Timer has nowhere to put a question, nobody to ask it of and no clock to read:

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

One run per way the chart states of answering a message, named for the state it rests in, the message that arrives and the way taken. A run the session answers nothing to is published too, with an empty `.wrote`, because half of what a session does is decline to answer:

| Run | Messages written |
| --- | ---: |
| `IexEquities.Fix.NotLoggedOn.LoginRequest.LoginAccepted` | 1 |
| `IexEquities.Fix.NotLoggedOn.LoginRequestTargetNotEqual` | 1 |
| `IexEquities.Fix.NotLoggedOn.LoginRequest.LoginAcceptedSequenceNumberGreater` | 2 |
| `IexEquities.Fix.NotLoggedOn.LoginRequest.LoginAcceptedSequenceNumberLess` | 1 |
| `IexEquities.Fix.NotLoggedOn.Receive` | 0 |
| `IexEquities.Fix.InStep.LoginRequest` | 2 |
| `IexEquities.Fix.InStep.ReceiveSequenceNumberGreater` | 2 |
| `IexEquities.Fix.InStep.ReceiveSequenceNumberLess` | 2 |
| `IexEquities.Fix.InStep.ReceiveSequenceNumberLessPossibleDuplicateEqual` | 1 |
| `IexEquities.Fix.InStep.SessionHeartbeat` | 1 |
| `IexEquities.Fix.InStep.SessionTestRequest` | 2 |
| `IexEquities.Fix.InStep.SessionResend` | 2 |
| `IexEquities.Fix.InStep.SessionReject` | 1 |
| `IexEquities.Fix.InStep.SessionResetGapFillEqual` | 1 |
| `IexEquities.Fix.InStep.SessionReset` | 1 |
| `IexEquities.Fix.InStep.SessionLogout` | 2 |
| `IexEquities.Fix.InStep.PayloadApplication` | 1 |
| `IexEquities.Fix.Behind.LoginRequest` | 3 |
| `IexEquities.Fix.Behind.ReceiveSequenceNumberGreater` | 2 |
| `IexEquities.Fix.Behind.ReceiveSequenceNumberLess` | 3 |
| `IexEquities.Fix.Behind.ReceiveSequenceNumberLessPossibleDuplicateEqual` | 2 |
| `IexEquities.Fix.Behind.SessionHeartbeat` | 2 |
| `IexEquities.Fix.Behind.SessionTestRequest` | 3 |
| `IexEquities.Fix.Behind.SessionResend` | 3 |
| `IexEquities.Fix.Behind.SessionReject` | 2 |
| `IexEquities.Fix.Behind.SessionReset` | 2 |
| `IexEquities.Fix.Behind.SessionLogout` | 3 |
| `IexEquities.Fix.Behind.PayloadApplication` | 2 |

## Files

| Program | What it is | Runs published |
| --- | --- | ---: |
| `IexEquities.Fix.emojic` | the venue's handshake | 28 |
| `IexEquities.Gateway.emojic` | the venue's order entry, under its session chart | 5 |
| `IexEquities.Market.emojic` | the venue's book and the matching over it | 11 |
| `IexEquities.Responder.emojic` | the venue's answers to a client | 4 |
| `IexEquities.DeepPlus.Feed.emojic` | the venue's DeepPlus feed | 11 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `replay.py` compiles each program against. They are written as hexadecimal because a frame holds any byte a protocol can carry and so does a program's output, so neither is text.

## What the programs are made of

| Program | Emoji | Different | Most used |
| --- | ---: | ---: | --- |
| `IexEquities.Fix.emojic` | 9,299 | 44 | ➕ 1,611 ❗️ 1,581 🔪 1,175 ➡️ 1,070 🖍 1,063 |
| `IexEquities.Gateway.emojic` | 2,990 | 46 | ➡️ 577 🖍 570 ❗️ 247 ➕ 233 🍇 195 |
| `IexEquities.Market.emojic` | 9,718 | 45 | ➡️ 2,630 🖍 2,615 ❗️ 897 ➕ 841 ⭕ 718 |
| `IexEquities.Responder.emojic` | 23,620 | 46 | ➡️ 3,987 🖍 3,974 ❗️ 3,214 ➕ 3,008 🔤 1,716 |
| `IexEquities.DeepPlus.Feed.emojic` | 10,695 | 42 | ➡️ 2,734 🖍 2,728 ➕ 1,219 ❗️ 1,165 ⭕ 639 |

## Running

A program here is **compiled first, and then takes two paths**: the file to read and the file to write. Emojicode 1.0 beta 2 has no standard input — the file package is the only way in or out — so nothing here is piped.

The compiler looks for its own packages in the directory it is run from, so that directory is where one of these is built and run — which is this one, and the lines below change to it from the root of the repository rather than leaving where you are standing to be guessed at. It is the directory it is run from and not the one the program is in, so the packages have to be reachable from here too; `emojicode/ReadMe.md` says how, and the line that does it is the one line below that is not about this venue.

Compile one of these, and run it on a frame published beside it. A published frame is hexadecimal, so it is turned back into bytes first, and so is the output it is held to:

```
cd emojicode/exchanges/iexequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec IexEquities.Fix.emojic
xxd -r -p < runs/fix/NotLoggedOn.LoginRequest.LoginAccepted.frame > frame.bin
./IexEquities.Fix frame.bin wrote.bin
xxd -r -p < runs/fix/NotLoggedOn.LoginRequest.LoginAccepted.wrote > want.bin
cmp want.bin wrote.bin
```
`replay.py` at the root does that for every program in this language and holds what each writes to the `.wrote` beside it, so a change here is caught without anybody running one by hand:

```
export EMOJICODEC=/path/to/emojicodec
python3 replay.py
```
The repository's `run.py`, which builds a stream of orders of your own and reads back what a market published, does **not** drive these. It carries an interpreter for a language of eight instructions, and no script carries a 56 megabyte compiler; it works on the other language's markets, whose layouts are published beside them.

