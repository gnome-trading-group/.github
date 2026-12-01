<!-- you looked. most don't. the rest of it is at gnometrading.group, behind `ls -a`. -->

<div align="center">

```
   ▄▄▄▄   ▄▄▄▄▄▄  ▄▄▄▄
  ██      ▀▀██▀▀  ██ ▀▀
  ██ ▄▄▄    ██    ██ ▄▄▄
  ▀█▄▄█▀    ██    ▀█▄▄█▀
```

**Gnome Trading Group**

We trade electronically, making markets and taking liquidity.<br>
Digital assets · prediction markets · equities · options

[gnometrading.group](https://gnometrading.group) · `contact@gnometrading.group`

</div>

<br>

```console
guest@gnome:~$ cat workshop/README.md
```

```
                   ┌──────────────────────────────────┐
   venues ═══ws═══▶│ SHARDS    collect · build books  │ ──▶ minute files
                   └──────────────────────────────────┘
                                    │ multicast
                                    ▼
                   ┌──────────────────────────────────┐
                   │ SESSION   strategy · OMS ·       │ ──▶ journal
                   │           risk · journal         │
                   └──────────────────────────────────┘
                                    │ orders / reports
                                    ▼
                   ┌──────────────────────────────────┐
   venues ◀══api═══│ GATEWAYS  sign · pace · track    │
                   └──────────────────────────────────┘
```

Market data comes in from each venue over websockets. Shards build the order
books, write minute files for research, and multicast books to trading
sessions. A session runs one strategy, the OMS and risk checks in a single
process, and journals everything it sees and does. Orders go out through
gateways, which handle signing, rate limits and order state for each venue.

```console
guest@gnome:~$ cat workshop/design.md
```

- Market data, strategy intents, orders and fills in a session all go through
  one sequencer, so replaying the journal reproduces the session exactly.
- The trading path is Java and doesn't allocate after startup, so there are no
  GC pauses.
- Research, backtests, paper and live trading all run the same runtime. A
  backtest isn't a separate model of the strategy.
- Strategies don't send orders. They state the position they want, and the
  OMS decides how to get there.

<br>

```console
guest@gnome:~$ cat careers.md
```

We're a small team, and everyone works on both research and production. If you
want to work with us, email `contact@gnometrading.group`.

<br>

<div align="center">
<sub><a href="https://gnometrading.group">gnometrading.group</a></sub>
</div>
