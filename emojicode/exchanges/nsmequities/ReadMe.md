# Nasdaq Stock Market Basic

The Emojicode programs generated from what Nasdaq Stock Market Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `emojicode/protocols`; what is here is this venue's own — the handshake it declares, and the book over its own internal order stream.

The same venue's programs in the repository's other language sit at the same path under that language's directory. They are not these with the emoji changed: each was generated from the models by its own backend, and the two do not come to the same program. Where they agree, what they agree on is the model.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026`
- Engine `Nasdaq.NsmEquities.Equities.Basic.TradingSession`
- OrderEntry `Nasdaq.NsmEquities.Orders.Ouch.v5.0`, session `SoupBin.Tcp`
- Feed `Nasdaq.NsmEquities.TotalView.Itch.v5.0.2026`

## The venue, end to end

A venue is declared as components that talk through one internal protocol, and each of them is a program here. Each reads one file and writes another, so they join by a file: what one is told to write is what the next is told to read.

| Program | Reads | Writes | What happens |
| --- | --- | --- | --- |
| `NsmEquities.Gateway.emojic` | `Nasdaq.NsmEquities.Orders.Ouch.v5.0` | `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` | a client's requests become the venue's own orders, under the session chart |
| `NsmEquities.Market.emojic` | `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` | `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` | the venue's own orders become its own events, by the trading chart |
| `NsmEquities.Responder.emojic` | `Nasdaq.NsmEquities.Orders.Ouch.v5.0` then `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` | `Nasdaq.NsmEquities.Orders.Ouch.v5.0` | the client's requests and the venue's own events become the client's answers, by the transforms |
| `NsmEquities.TotalView.Feed.emojic` | `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` | `Nasdaq.NsmEquities.TotalView.Itch.v5.0.2026` | the venue's own events become market data, by the transforms |

From the root of the repository, one published run through all of it. The compiler wants its packages in the directory it is run from, and a published frame is hexadecimal, so it is turned back into bytes first and what comes out of the last program is held to the run published beside it:

```
cd emojicode/exchanges/nsmequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec NsmEquities.Gateway.emojic
emojicodec NsmEquities.Market.emojic
emojicodec NsmEquities.TotalView.Feed.emojic
xxd -r -p < runs/gateway/crossing.frame > requests.bin
./NsmEquities.Gateway requests.bin orders.bin
./NsmEquities.Market orders.bin events.bin
./NsmEquities.TotalView.Feed events.bin packets.bin
xxd -r -p < runs/totalview.feed/entered-crossing.wrote > want.bin
cmp want.bin packets.bin
```
Every such join is stated in `manifest.json` at the root, as two files that hold the same bytes - what one program should write and what the next is given - and `python3 check.py` holds each pair to it.

## Gateway

`NsmEquities.Gateway.emojic` reads a client's packets in `Nasdaq.NsmEquities.Orders.Ouch.v5.0` and writes each request the venue's transforms name as one of the venue's own messages, which is what the market reads. It follows the session the venue's chart states, so a request is admitted only where that chart receives one.

What was settled when the program was written rather than asked while it ran:

- timestamp is when the sequencer took the message, and a program reading one file and writing another has no clock and is given no time by the request, so it is written as 09:30 on 2 January 2026, 5:00 behind UTC, the venue's open on a day chosen for its published runs rather than read from anything
- sequence is a message's place in the order the engine is sent them, which the venue's sequencer states; with one gateway and nothing between it and the engine, this counts them itself, from one
- the session is SoupBin Tcp: a connection opens in NotLoggedIn, and a request is admitted only while it rests in LoggedIn, which is where the chart receives the other end's own data. A login moves the connection as the chart says an accepted one does; whether to accept it is the session program's to say and was settled there
- an order is held to 4 rules as it arrives, in the order the venue's transforms write them, and one failing any is not numbered and not sent to the engine: quantity from 1 to 999999; price from 0 to 1999999900; timeinforce one of '0', '3'; side one of 'B', 'S', 'T', 'E'

What the venue declares of its order entry that this program does not run, and why:

- ouch_replace_order: it replaces an order, which needs what the order it replaces has executed and the side and display it was entered with, and the first of those is the engine's to say
- the 9 responses it declares: each answers a client from an event of the engine and what the gateway remembers of the order, and a program reading one stream and writing one has the client's requests to read and the engine to write to, and neither the engine's events nor the client the other way round
- ouch_rejected_replace_quantity: it is a rule about replace_order_message, which is not the request an order is entered by
- ouch_rejected_replace_time_in_force: it is a rule about replace_order_message, which is not the request an order is entered by
- ouch_rejected_symbol: it holds the field to a security the venue lists, and the venue declares no one security

Each run is a client's packets and what the gateway should write for them. A run nobody logged in for is published with nothing to write, because declining is half of what a gate does:

| Run | Requests | Bytes written |
| --- | ---: | ---: |
| `NsmEquities.Gateway.crossing` | 3 | 147 |
| `NsmEquities.Gateway.unadmitted` | 3 | 0 |
| `NsmEquities.Gateway.sweeping` | 3 | 147 |
| `NsmEquities.Gateway.selling` | 2 | 98 |
| `NsmEquities.Gateway.cancelling` | 3 | 125 |
| `NsmEquities.Gateway.day` | 8 | 370 |
| `NsmEquities.Gateway.rejecting` | 4 | 98 |
| `NsmEquities.Gateway.immediate` | 3 | 147 |

## Market

`NsmEquities.Market.emojic` reads the internal order stream Nasdaq Stock Market Basic declares — `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026` — holds a book of price levels on each side, matches them whenever they cross, and writes the venue's own messages back out. It runs the `Nasdaq Equities Basic` day, and stamps every message it publishes with the security that day is declared for.

**Its book holds whatever price arrives.** A level is reached by its price rather than by an index into a tape, so nothing here is banded around a declared reference and no order is refused for being far from one. What this market does refuse, it refuses because the day it runs says to.

What was settled when the program was written rather than asked while it ran:

- the day is Nasdaq Equities Basic, in the phases Continuous; it starts in Continuous
- an order is a quantity at a price: the book holds whatever price arrives, because a list reaches a level by value and not by an index that has to fit in a byte

Each run below is published as a `.frame` of the orders put to it and a `.wrote` of what the market published. Each was held to the C# parser on both halves, and to a second book in C# that must agree on every trade, before it was published:

| Run | Orders | Trades | Refused |
| --- | ---: | ---: | ---: |
| `NsmEquities.Market.crossing` | 3 | 1 | 0 |
| `NsmEquities.Market.sweeping` | 3 | 2 | 0 |
| `NsmEquities.Market.selling` | 2 | 1 | 0 |
| `NsmEquities.Market.cancelling` | 2 | 0 | 0 |
| `NsmEquities.Market.day` | 7 | 4 | 0 |
| `NsmEquities.Market.replacing` | 6 | 2 | 0 |
| `NsmEquities.Market.eliminating` | 5 | 2 | 0 |
| `NsmEquities.Market.entered-crossing` | 3 | 1 | 0 |
| `NsmEquities.Market.entered-sweeping` | 3 | 2 | 0 |
| `NsmEquities.Market.entered-selling` | 2 | 1 | 0 |
| `NsmEquities.Market.entered-cancelling` | 2 | 0 | 0 |
| `NsmEquities.Market.entered-day` | 7 | 4 | 0 |
| `NsmEquities.Market.entered-rejecting` | 2 | 1 | 0 |
| `NsmEquities.Market.entered-immediate` | 3 | 1 | 0 |

## Responder

`NsmEquities.Responder.emojic` writes what a client is answered with, in `Nasdaq.NsmEquities.Orders.Ouch.v5.0`: each event of the engine's that the venue's transforms declare an answer for, as that answer. An answer is written from two things at once - the engine's event, and what the client entered of the order it is about - and a program reads one file, so its input is the two joined: the client's packets exactly as the gateway read them, a packet stating no length, and then the venue's own events exactly as the market wrote them. A request is answered as it is read only where the venue answers one as it arrives - a reject for an order the gateway turns away, or a confirmation where the venue confirms an order as the gateway takes it. Otherwise the requests are read to remember where each order was entered, numbered as the gateway numbers them, which is how an event naming an order by its number finds what the client called it and whatever else of what it entered the answer carries back.

What was settled when the program was written rather than asked while it ran:

- timestamp is when an answer is sent where the engine's event does not say, and a program reading one file and writing another has no clock, so it is written as nought
- it reads the client's requests first and the engine's events after them, in one file: the requests end at a packet stating no length, and everything after that is the engine's
- an answer is written as what it answers is read: a reject as its request is, and so ahead of every answer to an event, and an answer to an event after the last request; answers to one event are written in the order the venue's transforms declare them

What the venue declares of its answers that this program does not write, and why:

- ouch_replaced: it answers replace_order_message, which is not the request an order is entered by, and only what was entered of an order is kept
- ouch_rejected: it is conditioned on refusal_reason=O, and this writes every answer its event is declared for
- ouch_replace_rejected: it is conditioned on Order.Pending=U, and this writes every answer its event is declared for
- ouch_eliminated: it is conditioned on time_in_force=3, and this writes every answer its event is declared for
- ouch_eliminated_market: it is conditioned on price=2147483647, and this writes every answer its event is declared for
- ouch_rejected_replace_quantity: the gateway beside this does not turn a request away by it, for the reason its own notes give
- ouch_rejected_replace_time_in_force: the gateway beside this does not turn a request away by it, for the reason its own notes give
- ouch_rejected_symbol: the gateway beside this does not turn a request away by it, for the reason its own notes give

Each run is the gateway's run of the same name and what the market should write for it, joined, and the answers this should write. Each was held to the C# parser reading the answers back through the order entry's own model before it was published:

| Run | Bytes of requests | Bytes of events | Answers | Bytes written |
| --- | ---: | ---: | ---: | ---: |
| `crossing` | 202 | 240 | 5 | 279 |
| `sweeping` | 202 | 303 | 7 | 357 |
| `selling` | 152 | 141 | 4 | 212 |
| `cancelling` | 166 | 137 | 3 | 157 |
| `day` | 416 | 604 | 16 | 804 |
| `rejecting` | 252 | 141 | 6 | 280 |
| `immediate` | 202 | 232 | 5 | 279 |

From the root of the repository, the same join made by hand - the client's requests, the packet stating no length, and what the gateway and the market make of those requests - and what the responder writes for it held to the run published beside it:

```
cd emojicode/exchanges/nsmequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec NsmEquities.Gateway.emojic
emojicodec NsmEquities.Market.emojic
emojicodec NsmEquities.Responder.emojic
xxd -r -p < runs/gateway/crossing.frame > requests.bin
./NsmEquities.Gateway requests.bin orders.bin
./NsmEquities.Market orders.bin events.bin
( cat requests.bin; printf '\0\0'; cat events.bin ) > joined.bin
./NsmEquities.Responder joined.bin answers.bin
xxd -r -p < runs/responder/crossing.wrote > want.bin
cmp want.bin answers.bin
```
## Feeds

`NsmEquities.TotalView.Feed.emojic` reads the venue's own events and writes each one the venue's transforms name as a packet of `Nasdaq.NsmEquities.TotalView.Itch.v5.0.2026`, one message to a packet. It writes 9 of the 10 events the venue declares for this feed.

What was settled when the program was written rather than asked while it ran:

- its times count from midnight in America/New_York, and a program with no clock library cannot ask when that zone changes, so the 260 changes from 1970 to the end of 2099 were read when it was written and are carried in it; a time past the last keeps the last offset

Events the venue declares for it that the program does not write, and why:

- totalview_stock_directory: it publishes a message for each Instrument, which a start of day does and an event read off a stream does not

Each run is what the market should write for the run of the same name, and the packets this should write for it:

| Run | Packets |
| --- | ---: |
| `NsmEquities.TotalView.Feed.crossing` | 4 |
| `NsmEquities.TotalView.Feed.sweeping` | 5 |
| `NsmEquities.TotalView.Feed.selling` | 2 |
| `NsmEquities.TotalView.Feed.cancelling` | 3 |
| `NsmEquities.TotalView.Feed.day` | 10 |
| `NsmEquities.TotalView.Feed.replacing` | 10 |
| `NsmEquities.TotalView.Feed.eliminating` | 4 |
| `NsmEquities.TotalView.Feed.entered-crossing` | 4 |
| `NsmEquities.TotalView.Feed.entered-sweeping` | 5 |
| `NsmEquities.TotalView.Feed.entered-selling` | 2 |
| `NsmEquities.TotalView.Feed.entered-cancelling` | 3 |
| `NsmEquities.TotalView.Feed.entered-day` | 10 |
| `NsmEquities.TotalView.Feed.entered-rejecting` | 2 |
| `NsmEquities.TotalView.Feed.entered-immediate` | 3 |

## Session

`NsmEquities.SoupBin.emojic` runs the chart `Nasdaq.SoupBinTcp` over `Nasdaq.NsmEquities.Orders.Ouch.v5.0`: it reads the other end's packets out of the file named by its first argument, holds the state the connection is in and the data the chart says it keeps, and writes the venue's own answers to the file named by its second.

**It reads the packet that arrived.** A reply field can be filled from a field of the packet that asked for it, and a guard can be run on one — so where the chart tells two answers apart by what the other end asked for, the program runs that guard rather than having it settled before it started. The runs below are named for the way each one takes, so a chart that states more than one way of answering a packet publishes a run for each.

What was settled when the program was written rather than asked while it ran:

- SessionId is answered in 'Accepted Session', and the chart states no value it opens with, so it is written as a venue pads an unset field
- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks; the 2 ways the chart tells that answer apart are guards on the arriving packet, and those are run

Transitions of the chart no program reading one file and writing another can run, because a Request, an Ask, a Handler or a Timer has nowhere to put a question, nobody to ask it of and no clock to read:

- Timer.Login is armed to fire after a wait, and a program reading one file and writing another has no clock to wait on
- Ask.Login is put to a handler, and a program reading one file and writing another has nobody to put it to
- Timer.Heartbeat is armed to fire after a wait, and a program reading one file and writing another has no clock to wait on
- Timer.Silence is armed to fire after a wait, and a program reading one file and writing another has no clock to wait on
- Timer.Login answers something that is not bytes, so no program reading one file and writing another can reach it
- Request.ResumeFrom answers something that is not bytes, so no program reading one file and writing another can reach it
- Receive.Payload.Application is the other end's own data rather than one packet this protocol names, so nothing in the frame tells it apart from the session's own packets
- Handler.Logout is put to a handler, and a program reading one file and writing another has nobody to put it to
- Request.Sequenced answers something that is not bytes, so no program reading one file and writing another can reach it
- Request.Heartbeat answers something that is not bytes, so no program reading one file and writing another can reach it
- Request.EndOfSession answers something that is not bytes, so no program reading one file and writing another can reach it
- Timer.Heartbeat answers something that is not bytes, so no program reading one file and writing another can reach it
- Timer.Silence answers something that is not bytes, so no program reading one file and writing another can reach it

One run per way the chart states of answering a packet, named for the state it rests in, the packet that arrives and the way taken. A run the session answers nothing to is published too, with an empty `.wrote`, because half of what a session does is decline to answer:

| Run | Packets answered |
| --- | ---: |
| `NsmEquities.SoupBin.NotLoggedIn.LoginRequest.RequestedSequenceNumber` | 1 |
| `NsmEquities.SoupBin.NotLoggedIn.LoginRequest` | 1 |
| `NsmEquities.SoupBin.NotLoggedIn.SessionDebug` | 0 |
| `NsmEquities.SoupBin.LoggedIn.SessionLogout` | 1 |
| `NsmEquities.SoupBin.LoggedIn.SessionDebug` | 1 |
| `NsmEquities.SoupBin.LoggedIn.SessionHeartbeat` | 1 |
| `NsmEquities.SoupBin.LoggedIn.LoginRequest` | 1 |

## Files

| Program | What it is | Runs published |
| --- | --- | ---: |
| `NsmEquities.SoupBin.emojic` | the venue's handshake | 7 |
| `NsmEquities.Gateway.emojic` | the venue's order entry, under its session chart | 8 |
| `NsmEquities.Market.emojic` | the venue's book and the matching over it | 14 |
| `NsmEquities.Responder.emojic` | the venue's answers to a client | 7 |
| `NsmEquities.TotalView.Feed.emojic` | the venue's TotalView feed | 14 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `replay.py` compiles each program against. They are written as hexadecimal because a frame holds any byte a protocol can carry and so does a program's output, so neither is text.

## What the programs are made of

| Program | Emoji | Different | Most used |
| --- | ---: | ---: | --- |
| `NsmEquities.SoupBin.emojic` | 446 | 42 | ➡️ 90 🖍 82 💭 41 ❗️ 33 ➕ 23 |
| `NsmEquities.Gateway.emojic` | 2,103 | 45 | ➡️ 518 🖍 512 ➕ 189 ❗️ 186 ⭕ 93 |
| `NsmEquities.Market.emojic` | 10,780 | 45 | ➡️ 2,907 🖍 2,892 ❗️ 987 ➕ 931 ⭕ 799 |
| `NsmEquities.Responder.emojic` | 7,547 | 47 | ➡️ 1,618 🖍 1,610 ❗️ 1,207 ➕ 699 🐻 522 |
| `NsmEquities.TotalView.Feed.emojic` | 8,257 | 45 | ➡️ 1,839 🖍 1,833 ❗️ 1,276 ➕ 775 🐻 520 |

## Running

A program here is **compiled first, and then takes two paths**: the file to read and the file to write. Emojicode 1.0 beta 2 has no standard input — the file package is the only way in or out — so nothing here is piped.

The compiler looks for its own packages in the directory it is run from, so that directory is where one of these is built and run — which is this one, and the lines below change to it from the root of the repository rather than leaving where you are standing to be guessed at. It is the directory it is run from and not the one the program is in, so the packages have to be reachable from here too; `emojicode/ReadMe.md` says how, and the line that does it is the one line below that is not about this venue.

Compile one of these, and run it on a frame published beside it. A published frame is hexadecimal, so it is turned back into bytes first, and so is the output it is held to:

```
cd emojicode/exchanges/nsmequities
ln -s /path/to/Emojicode-1.0-beta.2-Linux-x86_64/packages packages
emojicodec NsmEquities.SoupBin.emojic
xxd -r -p < runs/soupbin/NotLoggedIn.LoginRequest.RequestedSequenceNumber.frame > frame.bin
./NsmEquities.SoupBin frame.bin wrote.bin
xxd -r -p < runs/soupbin/NotLoggedIn.LoginRequest.RequestedSequenceNumber.wrote > want.bin
cmp want.bin wrote.bin
```
`replay.py` at the root does that for every program in this language and holds what each writes to the `.wrote` beside it, so a change here is caught without anybody running one by hand:

```
export EMOJICODEC=/path/to/emojicodec
python3 replay.py
```
The repository's `run.py`, which builds a stream of orders of your own and reads back what a market published, does **not** drive these. It carries an interpreter for a language of eight instructions, and no script carries a 56 megabyte compiler; it works on the other language's markets, whose layouts are published beside them.

