# Temperature-Controlled Fan & Ultrasonic Mist Generator

[Tiếng Việt](README.vi.md) · [Watch the prototype on YouTube](https://www.youtube.com/watch?v=nQPNTrD4Em0) · [Build photos](docs/prototype.md)

Three analog boards control a 12 V fan and a piezoelectric mist generator. The fan responds gradually to temperature through pulse-width modulation. A separate threshold circuit switches the mist generator on when the temperature rises to about 51 °C. Both boards share an adjustable LM2596 supply.

| [▶ Watch the demo](https://www.youtube.com/watch?v=nQPNTrD4Em0) | [Explore the assembled boards](docs/prototype.md) |
|:---:|:---:|
| [![Enclosed fan and temperature display](images/prototype.png)](https://www.youtube.com/watch?v=nQPNTrD4Em0) | ![Fan, mist and supply PCBs after soldering](images/boards.png) |

## Prototype results

The student team's project report (§3.1, printed page 39) records these observations. The original measurement traces were unavailable for independent verification.

| Parameter | Reported result |
|---|---|
| Fan control range | 25–45 °C |
| Maximum fan power | Approximately 12 W |
| Mist activation | Approximately 51 °C against a 50 °C design target |
| Shared supply | 12 V DC, approximately 1.4 A with both loads at full operation |

Two limitations stood out during integration. Airflow dispersed the mist until it was hard to see, and the two branches showed different voltage drops under load. [The bench plan](docs/prototype.md) describes how to quantify both effects.

## Circuit architecture

| Board | Signal path | Proteus project |
|---|---|---|
| [Fan control](hardware/fan/README.md) | NTC → NE5534 → NE555 PWM → BD139 → fan | [machquat_final](hardware/fan/machquat_final.pdsprj) |
| [Mist control](hardware/mist/README.md) | NTC → LM358 → relay → NE555 → IRFZ44N → piezo | [phunsuong_final](hardware/mist/phunsuong_final.pdsprj) |
| [Power supply](hardware/supply/README.md) | Isolated low-voltage AC → bridge → filter → LM2596 → 12 V DC | [machnguonxung_final](hardware/supply/machnguonxung_final.pdsprj) |

The mist oscillator targets **113 kHz**. Each board with an inductor has its own **220 µH** L1. The supply inductor stores energy in the buck converter, while the mist inductor forms part of the piezo drive network.

## Review the design

Download and extract the repository, then open each project in Proteus Design Suite with schematic and PCB support. No firmware is required. See the [release notes](docs/prototype.md#design-files) for changes to the public copies and missing 3D models.

> **Power input** — J1 on the supply board is for the isolated transformer secondary. The report specifies 12 VAC. Never connect mains directly to J1. Verify the transformer and board ratings before testing.

This repository documents a team prototype. The published copies have passed archive and text checks. Opening them in Proteus, running design rule checks and repeating the bench tests are still pending.
