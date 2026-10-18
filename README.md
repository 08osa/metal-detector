# Metal Detector (555 Timer + Search Coil)

> Electromagnetic Field Theory (EE 3481) design project · team project · prototype cost about 120 SAR

A simple short-range **metal detector** based on **electromagnetic induction**. A 555 timer drives an oscillator with a search coil. When metal comes near the coil, eddy currents in the metal change the coil's field and inductance, which shifts the oscillation and changes the buzzer tone.

## Circuit
| Schematic (Multisim) | Breadboard layout |
|---|---|
| <img src="docs/schematic.jpg" width="420"> | <img src="docs/breadboard.png" width="380"> |

| Part | Value |
|---|---|
| NE555 timer | Astable oscillator |
| R1, R2 | 47 kΩ, 10 kΩ |
| C1, C5 | 2.2 µF |
| C2 | 100 nF |
| C3 | 10 µF (coupling to the buzzer) |
| L1 (search coil) | 2 mH |
| Buzzer | Audible alert |
| Supply | 9 V battery |

## Theory in short
- Field strength of the coil: **H = N·I / L** (turns × current / coil length). More turns or more current gives a stronger field and a longer detection range.
- A nearby metal object picks up **eddy currents**, which create an opposing secondary field. The circuit senses this as a change in the coil's effective inductance.

## Build and test notes
- A first design with two inductors in anti-parallel was hard to model and was replaced by the 555-based oscillator.
- Detection strength was raised by adding turns to the search coil.
- Voltages and currents were measured with a multimeter and waveforms with an oscilloscope. Coil inductance was measured with an LCR meter (L = ΔV/ΔI method as a cross-check).

## Applications
Security screening, archaeology and treasure hunting, industrial quality control, and construction (finding rebar and pipes).
