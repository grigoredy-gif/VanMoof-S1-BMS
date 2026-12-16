# S1 BMS: a battery board I designed and chose not to order

I'm Edy Grigore, an Electrical Engineering student at the University of Twente
and a freelance electrical engineer for Segreto E-Bikes NL, a two-person e-bike
start-up. After a new main controller for the [VanMoof
S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU) and one for the older
[S1](https://github.com/grigoredy-gif/VanMoof-S1-ECU), this is the third VanMoof
board: a battery management system (BMS) for a 36 V pack in the S1.

The design is finished, down to the production files. It was never ordered, and
that is the most important decision in this repository.

![3D view of the BMS board, parts side up](images/render-angle.jpg)

*A 3D view from KiCad, not a photo: no board has been made. The balance connector
on the left has no 3D model, so only its solder pads show.*

> **This repository is a showcase, not an open-source project, and not a BMS to
> copy.** It tells the story of the design and of why it stopped. The schematic,
> the board and production files stay private. The board has never been built or
> tested, so nothing here should be used to protect a real battery. All rights
> reserved, see [LICENSE](LICENSE).

More detail: [the design choices](docs/design-choices.md) · [why it isn't in a
bike](#why-i-didnt-order-it)

**The three VanMoof boards:** [ECU S2](https://github.com/grigoredy-gif/VanMoof-S2-ECU) (built, in the bike) ·
[ECU S1](https://github.com/grigoredy-gif/VanMoof-S1-ECU) (ordered) ·
S1 BMS (this one: designed, not ordered)

## Where the project stands (December 2026)

| Part | State |
|---|---|
| Design | schematic, placement and routing finished; KiCad's rule checks are clean |
| Production files | made on 14 December 2026, to get a quote |
| Ordered | no, because of safety concerns |
| Built or tested | no; every figure here is calculated |
| Firmware | not written |
| The bikes | will use a ready-made, accredited BMS that we found for a good price |
| This board | a fun project on the shelf; maybe I'll order and test it one day |

## Why this board exists

VanMoof went bankrupt in 2023, and its batteries are as hard to replace as its
electronics. Segreto E-Bikes NL gives these bikes a second life with a new
battery, and every lithium pack needs a BMS. It watches each group of cells and
disconnects the pack when something is wrong: a cell too full or too empty, too
much current, too much heat.

I wanted to know if I could design one that is small, can be assembled by
JLCPCB, and costs about €120 to €130 for five boards. On paper, the answer was
yes.

## Why I didn't order it

A main controller that fails leaves you with a bike that doesn't work. A BMS
that fails can leave you with a lithium battery that nothing is protecting. That
is a different kind of mistake, and it needs a different kind of proof.

A clean rule check says that the board matches its schematic. It doesn't say
that the board will disconnect a short circuit in time, every time, for years.
This is what still stood between my files and a battery I would trust:

- **The protection depends on software that doesn't exist yet.** The monitor
  chip has to be set up for ten cells by the microcontroller before it can do
  its job.
- **Nothing has been tested:** no short circuit, no overcharge, no heat, no
  ageing.
- **The current and temperature figures are estimates.** I already had to correct
  them downwards once.
- **Nobody independent has reviewed or certified it.**

Then we found a BMS we can simply buy. It is accredited, and it is cost-effective
too. For a bike that somebody rides and charges at home, that settles it. The
ready-made one goes in the bike, and mine stays a project for fun.

## What the board would do

```mermaid
flowchart LR
    CELLS["10 cell groups in series<br/>36 V pack"] -->|"cell voltages"| MON["Battery monitor chip"]
    NTC["Temperature sensor"] --> MON
    MON -->|"on / off"| SW["Charge and discharge<br/>switches"]
    CELLS --> SW --> OUT["Bike and charger"]
    OUT -->|"return current"| SH["Current measurement"] --> CELLS
    SH --> MON
    MCU["Microcontroller"] <-->|"settings, readings"| MON
    MCU <--> UART["Service port"]
```

- **Measures** the voltage of all ten cell groups, the pack current and a
  temperature.
- **Switches** charging and discharging separately, with two transistors back to
  back in the positive line.
- **Reports** over a small service port, so you can see what each cell is doing.
- **Starts safe:** by design, both switches stay off until the microcontroller has
  set up the monitor.

## Key numbers

| | |
|---|---|
| Board | 60.5 × 32.5 mm, 2 layers, all parts on one side |
| Parts | 69 parts of 30 types, all in JLCPCB's parts library |
| Pack | 10 cell groups in series, 42 V when full |
| Continuous current | about 7 to 8 A, estimated and not measured |
| Cost estimate | about €117 to €126 for five assembled boards, delivered |
| Rule checks | 0 errors, 0 open connections, schematic and board agree |
| Decision log | 15 entries, each with a date and a reason |

## How it went

| When (2026) | What happened |
|---|---|
| 26 November | Specification, then a check of it against the datasheets: five corrections before any drawing. Schematic and first placement. |
| 26 November | A last look before routing showed three weaknesses in that placement. Back to the drawing board instead of routing around them. |
| 27 November | Revised placement approved, board routed, rule check clean. |
| 14 December | Production files made for a quote. |
| December | Decided not to order. A ready-made, accredited BMS goes in the bikes. |

## What I learned

- **Finished is not the same as safe.** "It passes every check" and "I'd sleep
  next to it while it charges" are two different statements.
- **Knowing when to buy is part of engineering.** Where a failure can hurt
  someone, testing and certification are worth more than a design of your own.
- **Estimate heat for the whole board, not part by part.** The first current
  rating was 15 A, because each part alone could take it. Together they get too
  hot, and the honest figure is about half.
- **Walk the current's path before you approve a placement.** It looked tidy, and
  it would have sent the full return current through the ground that the monitor
  measures against. [The details](docs/design-choices.md)
- **Datasheets beat memory.** All five corrections to my specification came from
  reading them properly.

## What would have to happen first

If I pick this up again, it starts on a bench and not in a bike:

1. Write the firmware, and make it fail towards "off".
2. Finish the last checks on the production files.
3. Power the board from a current-limited supply with ten simulated cells, with
   no lithium anywhere near it.
4. Trip every protection on purpose, many times, and measure how fast it acts.
5. Measure the temperature at full current in a closed box.
6. Have somebody who does this for a living look at it.

Even after all that it would be a test board. The bikes keep the accredited one.

## Another view

![3D view from the other end](images/render-angle-2.jpg)

*From the other end. Pad names are left off on purpose.*

## Tools and skills

- **Design:** KiCad 10 driven by Python scripts, from the schematic to the last
  trace, so the whole board can be rebuilt from source.
- **Production:** designed for JLCPCB assembly with LCSC parts, inside a fixed
  budget.
- **Skills:** battery protection, power switching at 36 V, current sensing,
  mixed-signal layout, thermal estimates, and deciding when not to build.

## Credits

- Designed as part of my work with Segreto E-Bikes NL.
- VanMoof is a trademark of its owner. This is an independent project, not made,
  endorsed or supported by VanMoof.

## License

Copyright © 2026 Edy Grigore. All rights reserved. See [LICENSE](LICENSE).

Edy Grigore
