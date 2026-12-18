# Nse Futures and Options Basic

The programs generated from what Nse Futures and Options Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `brainfuck/protocols`; what is here is this venue's — the handshake it declares, and the book its own reference price bands.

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

- nnf_order_modification: it replaces an order, which needs what the order it replaces has executed and the side and display it was entered with, and the first of those is the engine's to say
- the 11 responses it declares: each answers a client from an event of the engine and what the gateway remembers of the order, and a program reading one stream and writing one has the client's requests to read and the engine to write to, and neither the engine's events nor the client the other way round
- nnf_modification_side: it is a rule about order_modification_request_message, which is not the request an order is entered by
- nnf_modification_contract: it is a rule about order_modification_request_message, which is not the request an order is entered by

Each run is a client's packets and what the gateway wrote for them. A run nobody logged in for is published with nothing written, because declining is half of what a gate does:

| Run | Requests | Bytes written |
| --- | ---: | ---: |
| `crossing` | 3 | 135 |
| `cancelling` | 3 | 117 |
| `unadmitted` | 3 | 0 |
| `day` | 8 | 342 |
| `immediate` | 3 | 135 |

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
| `NseFo.Gateway.bf` | the venue's order entry, under its session chart | 5 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `check.py` runs. A market also publishes a `.messages.json`, which is what it reads and writes flattened out of its model — that is what lets `run.py` build an order of your own rather than only replay what shipped.

## What the programs are made of

| Program | `+` | `-` | `<` | `>` | `[` | `]` | `.` | `,` | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `NseFo.Nnf.bf` | 2,696 | 1,158 | 2,933 | 2,946 | 718 | 718 | 283 | 99 | 11,551 |
| `NseFo.NnfDirect.bf` | 2,735 | 1,197 | 2,927 | 2,940 | 718 | 718 | 289 | 67 | 11,591 |
| `NseFo.Gateway.bf` | 18,190 | 31,421 | 625,001 | 625,049 | 34,714 | 34,714 | 83 | 641 | 1,369,813 |

## Running

A session is replayed rather than driven, because what it answers is decided by its chart and the packet that arrives:

```
bf brainfuck/exchanges/nsefo/NseFo.Nnf.bf < frame.bin
```
Any interpreter will do that holds to the dialect these are generated for, which `brainfuck/dialect.bf` will ask yours about.

