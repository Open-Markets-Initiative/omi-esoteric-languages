# Nasdaq Stock Market Basic

The programs generated from what Nasdaq Stock Market Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `brainfuck/protocols`; what is here is this venue's — the handshake it declares, and the book its own reference price bands.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `Nasdaq.NsmEquities.BasicMatchingEngine.Ipc.v2026`
- Engine `Nasdaq.NsmEquities.Equities.Basic.TradingSession`
- OrderEntry `Nasdaq.NsmEquities.Orders.Ouch.v5.0`, session `SoupBin.Tcp`
- Feed `Nasdaq.NsmEquities.TotalView.Itch.v5.0.2026`

## Session

`NsmEquities.SoupBin.bf` runs the chart `Nasdaq.SoupBinTcp` over `Nasdaq.NsmEquities.Orders.Ouch.v5.0`: it reads the other end's packets from standard input, holds a state, and writes the answers the chart says to write.

What was settled when the program was written rather than asked while it ran:

- Authenticating: Handler.Login.Accepted is taken as the chart writes it, so the program never asks
- 'Accepted Session' answers the opening SessionId, which the chart states no value for, so it is written as a venue pads an unset field

Transitions of the chart no program with one input and one output can run, because a Request, a Handler or an Ask has nowhere to put a question and nobody to ask it of:

- Timer.Login answers something that is not bytes, so no program with one input and one output can reach it
- Request.ResumeFrom answers something that is not bytes, so no program with one input and one output can reach it
- Request.Sequenced answers something that is not bytes, so no program with one input and one output can reach it
- Request.Heartbeat answers something that is not bytes, so no program with one input and one output can reach it
- Request.EndOfSession answers something that is not bytes, so no program with one input and one output can reach it
- Timer.Heartbeat answers something that is not bytes, so no program with one input and one output can reach it
- Timer.Silence answers something that is not bytes, so no program with one input and one output can reach it
- nothing dispatches to 'Client Soup Bin Tcp Packet', so Receive.Payload.Application arrives as a packet this state has no arm for, and is read and dropped like any other
- entering NotLoggedIn: Send Timer.Login after State:LoginInterval goes somewhere that is not the wire
- entering Authenticating: Send Ask.Login goes somewhere that is not the wire
- entering LoggedIn: Send Timer.Heartbeat after State:HeartbeatInterval goes somewhere that is not the wire
- entering LoggedIn: Send Timer.Silence after State:SilenceInterval goes somewhere that is not the wire

One run per transition of the chart, named for the state it rests in and the packet that arrives. A run the session answers nothing to is published too, with an empty answer, because half of what a session does is decline to answer:

| Run | Packets answered |
| --- | ---: |
| `NotLoggedIn.LoginRequest` | 1 |
| `NotLoggedIn.SessionDebug` | 0 |
| `LoggedIn.SessionLogout` | 1 |
| `LoggedIn.SessionDebug` | 1 |
| `LoggedIn.SessionHeartbeat` | 1 |
| `LoggedIn.LoginRequest` | 1 |

## Files

| Program | What it is | Runs published |
| --- | --- | ---: |
| `NsmEquities.SoupBin.bf` | the venue's handshake | 6 |

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `check.py` runs. A market also publishes a `.messages.json`, which is what it reads and writes flattened out of its model — that is what lets `run.py` build an order of your own rather than only replay what shipped.

## What the programs are made of

| Program | `+` | `-` | `<` | `>` | `[` | `]` | `.` | `,` | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `NsmEquities.SoupBin.bf` | 2,742 | 537 | 1,836 | 1,844 | 564 | 564 | 33 | 29 | 8,149 |

## Running

A session is replayed rather than driven, because what it answers is decided by its chart and the packet that arrives:

```
bf brainfuck/exchanges/nsmequities/NsmEquities.SoupBin.bf < frame.bin
```
Any interpreter will do that holds to the dialect these are generated for, which `brainfuck/dialect.bf` will ask yours about.

