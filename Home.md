# PadBridge

*Deutsch: [DOC.de.md](https://github.com/ThrowingSnow/PadBridge/blob/main/DOC.de.md)*

This guide walks through setting up PadBridge on a Mac, a Linux machine and
Windows. Every installation can run on its own (pad → MIDI and keyboard/mouse
on the same computer) or work together with a second installation over the
network, in both directions.

```
 Computer A (pad in hand)                        Computer B (peer)
 ┌──────────────────────────┐   UDP 48100,      ┌──────────────────────────────┐
 │ Xbox 360 / PS4 pad       │   HMAC-signed     │ virtual Xbox 360 pad         │
 │ MIDI port "PadBridge"    │ ────────────────► │ MIDI port "PadBridge"        │
 │ keyboard/mouse           │ ◄──────────────── │ virtual keyboard/mouse       │
 │ LED ring / light bar     │  rumble, MIDI     │ (games, Sunshine/Moonlight,  │
 └──────────────────────────┘  clock back       │  Wine, Bitwig, …)            │
                                                └──────────────────────────────┘
```

The virtual game pad on the receiving side exists on Linux (uinput) and on
Windows (with the free ViGEmBus driver). A Mac as receiver accepts MIDI and
keyboard/mouse; a virtual game pad would need a driver on macOS.

Ready-made builds for all three systems are on the
[Releases](https://github.com/ThrowingSnow/PadBridge/releases) page. Building
from source is only needed if you want to work on the code.

> **The user interface is in German for now.** This guide names every button
> and tab as it appears in the app, with a translation in brackets, e.g.
> **Netzwerk** (Network).




## Pages

1. [Mac](Mac)
2. [Linux](Linux)
3. [Windows](Windows)
4. [Using PadBridge](Using-PadBridge)
5. [Connecting two computers](Connecting-two-computers)
6. [Linux service and MIDI for Bitwig](Linux-service-and-MIDI-for-Bitwig)
7. [Settings](Settings)
8. [Troubleshooting](Troubleshooting)
9. [Security](Security)
10. [The old Swift app and padbridge-netpad](The-old-Swift-app-and-padbridge-netpad)
