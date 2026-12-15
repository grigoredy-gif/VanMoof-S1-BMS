# The design choices

[Back to the overview](../README.md)

The board was never built, so everything here is reasoning and calculation, not
measurement.

## The placement that looked fine

The first placement was tidy: every block had its own corner and nothing
overlapped. Before drawing the first trace, the paths of the current and of the
small signals were followed across it. Three things were wrong, and no rule check
would have reported any of them:

| What was wrong | Why it matters | What changed |
|---|---|---|
| The current-sense resistor sat on the far side of the board | The full return current would cross the ground that the monitor chip measures against, and the sense lines would be about 30 mm long | It moved next to the monitor; the sense lines became about 5 mm |
| The microcontroller was far from everything it talks to | Long detours past the noisy supply | It moved to the middle, facing its connectors |
| The 5 V converter stood among the measuring parts | Switching noise a few millimetres from the most sensitive inputs | It moved to the far edge |

The return current now has its own strip of copper, and the measuring ground
stays quiet.

## How much current, honestly

The first estimate said 15 A continuous. It looked at each part alone, and each
part alone could take it. But all the losses end up in the same small board, and
a board this size can only give away so much heat.

Counting everything together, the two switches, the sense resistor and the
copper itself, gives about 7 to 8 A. A better transistor with the same footprint
would raise that to 9 or 10 A for a few euros more.

It's a good example of why I'd want measurements before trusting this board.

## A solder iron can break a capacitor

The battery wires are thick, so soldering them puts a lot of heat and force into
the board. Ceramic capacitors can crack from that, and a cracked capacitor across
a battery can become a short circuit. So no ceramic capacitor sits behind one of
the four big wire pads, and the script that places the parts checks this every
time it runs.

## Cell 1 at the bottom, or at the top?

The balance connector could count the cells from either end. Counting the usual
way would have made all ten lines cross each other. Counting from the top of the
pack lets them run straight to the chip, without a single extra via. The catch is
the wiring: a harness made the other way round would be wrong, so both ends of
the connector are marked on the board.

[Back to the overview](../README.md)
