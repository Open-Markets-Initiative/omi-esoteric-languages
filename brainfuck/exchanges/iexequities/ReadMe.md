# Investors Exchange Equities Basic

The programs generated from what Investors Exchange Equities Basic declares, rather than from one protocol's model. A protocol's decoder is the same program whoever speaks it and sits under `brainfuck/protocols`; what is here is this venue's — the handshake it declares, and the book its own reference price bands.

## Declared

What the venue says it speaks, read from its own declaration and not kept as a list here:

- Ipc `Iex.IexEquities.BasicMatchingEngine.Ipc.v2026`
- Engine `Iex.IexEquities.Equities.Basic.TradingSession`
- OrderEntry `Iex.IexEquities.OrderEntry.Fix.v2.91`, session `Fix`
- Feed `Iex.IexEquities.DeepPlus.IexTp.v1.05`

## Session

`IexEquities.Fix.bf` runs the chart `Iex.IexEquities.Fix` over `Iex.IexEquities.OrderEntry.Fix.v2.91`: it reads the other end's FIX messages from standard input, holds a state, and writes the answers the chart says to write.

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

Under `runs/`, in a folder named for each program, is a `.frame` per run, holding the bytes it was given as hexadecimal, and a `.wrote` holding what it wrote for them. Those are what `check.py` runs. A market also publishes a `.messages.json`, which is what it reads and writes flattened out of its model — that is what lets `run.py` build an order of your own rather than only replay what shipped.

## What the programs are made of

| Program | `+` | `-` | `<` | `>` | `[` | `]` | `.` | `,` | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `IexEquities.Fix.bf` | 159,069 | 162,273 | 2,362,122 | 2,362,143 | 168,472 | 168,472 | 2,215 | 132 | 5,384,898 |

## Running

A session is replayed rather than driven, because what it answers is decided by its chart and the packet that arrives:

```
bf brainfuck/exchanges/iexequities/IexEquities.Fix.bf < frame.bin
```
Any interpreter will do that holds to the dialect these are generated for, which `brainfuck/dialect.bf` will ask yours about.

