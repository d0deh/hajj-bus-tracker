# Hajj bus tracker

A tool that followed about 24,400 buses during Hajj 2026, so you could ask later: where was this bus at this time?

<img src="docs/images/bus.svg" alt="A bus drawn from 488 small squares" width="720">

Each square is one request for up to 50 buses. The last round of the season took 488 requests, and all of them worked.

I built this as contract work. The code, the bus list and the data are private, so this page shows what the tool does and how it held up. The numbers are from the real season. The examples come from running the real tool on made-up buses, with the output shortened a little.

## The season in numbers

| | |
|---|---|
| Time running | 31.5 days |
| Different plates checked | 24,403 |
| Rounds of the whole fleet | 1,353 |
| Rounds without one failed request | 1,347 |
| Average time for a round | about 3 minutes |
| Records saved | 28,584,756 |

18.8 million of those records are GPS positions. Another 9.7 million say that a bus was known but had no position to give. The other 43,904 say that the tracking service didn't know the plate.

## What it does

**It goes round the fleet.** About every half hour it asks a tracking service for the last known position of every bus, 50 at a time, and saves the answers in a database.

```
$ busrec serve --once
Accepted:  900
Rejected:  0
sweep complete  chunks=18/18 failed=0 elapsed=0.27s
```

A sweep is one round of the fleet, and a chunk is one request. This one ran against a pretend tracking service on one computer, so it was much faster than a real round.

**It answers questions about the past.** Give it a plate and a time, and it finds the nearest saved position. The answer comes from the database, so it still works after the season is over.

```
$ busrec history "1829 L R J" --at 2026-12-28T09:07:10Z
Plate:   1829 L R J
Target:  2026-12-28T09:07:10+00:00  (+/-5m window)

  recorded_at                       lat       lon    spd   delta from target
  2026-12-28T09:07:07+00:00     21.4359   39.9056   47.1   -2s
```

**It says when it doesn't know.** If nothing was saved near that time, it doesn't guess. It lists the possible reasons, then shows the nearest position it has and how far off it is.

```
No stored pings within +/-5m.

This could mean:
  - the service wasn't running
  - the bus wasn't in the fleet at that time
  - the bus had no GPS coverage
  - data/plates.csv didn't include this plate
```

**It checks claims.** Someone says a bus was at a certain place at a certain time. The tool asks the tracking service whether that's right and keeps a record of the answer. It can do this for one bus or for a whole spreadsheet.

## How it works

```mermaid
flowchart LR
  A[Bus list] --> B[Collector]
  B -->|50 buses at a time| C[Tracking service]
  C --> B
  B -->|saves every answer| D[(Database)]
  D --> E[Where was this bus?]
```

It is a Python command-line tool with a PostgreSQL database. It ran as a background service on a Linux server in Saudi Arabia.

Every request is recorded too, including the ones that failed. If a bus is missing at some moment, you can find out whether the bus had no signal or the request went wrong.

## What was hard

**The tracking service failed sometimes.** 453 of 657,354 requests failed for good, which is about 1 in 1,450. All of them fell in six bad rounds. Each request gets three tries. If the third one fails, the tool writes down the error and carries on with the rest of the fleet, and those buses are asked for again in the next round.

For this page, the pretend service was made to fail on purpose. One request recovered on its second try. Another failed all three times, and the other 17 were still saved:

```
sweep complete  chunks=17/18 failed=1 elapsed=6.31s
```

**It couldn't afford to lose a round.** Each group of 50 is saved before the next one is requested. As a check, the tool was stopped dead partway through 2,000 made-up buses, after the first 1,000. All 1,000 were in the database. The next run collected the full 2,000.

**A bus with no news isn't a missing bus.** "No position", "unknown plate" and "the request failed" mean different things, so they are saved as different things. If the service hands back the same old GPS report again, it is saved only once.

**Nobody can watch a server for a month.** Every ten minutes, a small script looked for five kinds of trouble, such as the collector stopping or the service refusing requests, and sent a message to my phone. A summary came every morning, so silence never had to mean that everything was fine. The database was backed up every night.

## What it doesn't do

- It has no map or dashboard. It collects and answers questions, and reports are made from its database.
- It records what the tracking service said. If a bus sent an old position, the tool saves that old position with its original time.
- It only knows where a bus was when it asked. Between two rounds, a bus could have gone somewhere and come back.
- It was built for one tracking service. Another one would need its own connection code.

## Tests

The tool has 245 tests, and some of them use a real database. They were run again for this page, and they all passed.

## How AI was used

I built this with AI. Claude Code wrote the code under my direction. It also ran the checks above and helped write this page.
