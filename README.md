# Floating high-voltage level shifter

**Moski reference design · 180 nm · 46 transistors · 6 cells**

This circuit translates a 0–3.3 V input into a 6.7–10 V output without inverting the bit. Both sides have a 3.3 V swing. The high side uses 6.7 V as its local ground.

A switchable pair of pull-ups cuts mean propagation delay from **6.13 ns to 3.13 ns** in the nominal simulation. The same schematic supports both modes.

[Portable circuit](circuit.json) · [Schematic](#schematic) · [Waveforms](#waveforms) · [Performance](#performance) · [Rebuild in Moski](#rebuild-in-moski) · [Paper](#paper)

## Schematic

![Analog Canvas schematic of C1 showing the two high-voltage branches on the left and the latch and feedback paths on the right](assets/schematic.svg)

[Open full-size schematic](assets/schematic.svg) · Drawn in Analog Canvas with the instance and net labels from [C1](circuit.json). Follow the two outer feedback wires from `I20` and `I19` back to the assist transistors `I5` and `I11`. The drawing simplifies body and isolation connections. Logic supply pins are implicit.

### Follow a rising edge

1. **Select a branch.** As input `P2` rises, `I1` turns on. Inverter `I6` turns off `I7`. The left branch draws current through `I2`, so `N9` begins to fall.
2. **Detect the first drop.** The strong pull-up and weak pull-down in detector `I13` put its switching threshold near the upper rail. It responds before `N9` has fallen through the full 3.3 V swing.
3. **Restore the opposite branch.** The detector drives `I15`. Its output turns on `I10` and turns off `I9`, charging `N14`. Detector `I12` then drives `N17` low. The cross-coupled NAND gates `I16` and `I17` latch a high output at `P7`.

### What changes in Ultra-fast mode?

With `P6` low, the two large pull-ups stay off. With `P6` high, both detector outputs briefly go high together during a transition. Gate `I18` detects this overlap. The latch state selects which pull-up receives a pulse.

- **Rising output** — `I19` turns on `I11` to charge `N14` faster.
- **Falling output** — `I20` turns on `I5` to charge `N9` faster.

As the opposite branch recovers, the overlap ends and the assist turns off. The latch holds the new state.

## Waveforms

![Rebuilt circuit over one 200 ns period with rising and falling edges aligned at the input midpoint](assets/waveforms.svg)

[Open full-size waveforms](assets/waveforms.svg) · The top panel aligns one cycle from each mode on the rising input edge. The lower panels align each edge separately and subtract 6.7 V from the output. The green trace reaches the midpoint about 3 ns earlier on both edges.

## Performance

Spectre transient simulation of the rebuilt schematic at the typical corner and 25 °C, with a 5 MHz input, 1 ns rise and fall times, and a 10 fF load from `P7` to `P3`.

| Metric | Fast | Ultra-fast | Reduction |
| --- | ---: | ---: | ---: |
| Rising delay | 6.003 ns | 3.015 ns | 49.8% |
| Falling delay | 6.249 ns | 3.251 ns | 48.0% |
| Mean of both delays | 6.126 ns | 3.133 ns | 48.9% |
| Net supply power | 345.87 µW | 262.77 µW | 24.0% |
| Energy per cycle | 69.17 pJ | 52.55 pJ | 24.0% |

Delay runs from the 1.65 V input crossing to the 8.35 V output crossing. Net power includes energy returned through the floating supply and excludes the input and mode drivers. Energy per cycle equals net power divided by 5 MHz.

### Did the GitHub round trip change the circuit?

Moski exported the source schematic, cloned the portable design from GitHub and rebuilt it with local devices. We generated separate netlists from the original and rebuilt schematics and simulated them side by side with identical models, stimuli and loads.

| Check | Original vs. rebuilt |
| --- | --- |
| Expanded connectivity | All 46 transistors and 272 terminals matched |
| Device parameters | All 938 compared values matched |
| Correct output transitions | Both passed 8 of 8 in Fast and 10 of 10 in Ultra-fast |
| Peak output difference | Below 1 nV across 114,664 paired samples |

The traces agree to numerical precision in this run. The test covers nominal schematic behavior at a fixed high-side return. It does not establish switching-node immunity, device stress margins, process-corner performance or post-layout timing.

## Rebuild in Moski

Use a Moski build that supports illustrated portable repositories. Open **Clone**, enter this repository’s URL, select a local device library and map the four block types. The repository contains the circuit geometry, connectivity and dimensions. Device models and library bindings stay local.

| Top-level pin | Function | Nominal voltage |
| --- | --- | --- |
| `P1` / `P5` | Input return / supply | 0 V / 3.3 V |
| `P2` | Logic input | 0–3.3 V |
| `P3` / `P4` | Floating return / supply | 6.7 V / 10 V |
| `P6` | Mode select | 6.7 V for Fast, 10 V for Ultra-fast |
| `P7` | Non-inverting output | 6.7–10 V |

**Device mapping.** `B1` and `B2` are five-terminal high-voltage N- and P-channel devices. `B3` and `B4` are six-terminal isolated N- and P-channel devices. Check terminal roles, well connections and voltage ratings before simulation. Widths are per finger in nanometres. A placeholder symbol preserves connectivity only.

**Hierarchy.** Start at `C1`. The child cells are an inverter (`C2`), a skewed detector (`C3`), two- and three-input NAND gates (`C4` and `C5`) and a two-input OR gate (`C6`).

<details>
<summary>Transient stimulus and measurement windows</summary>

- Ramp the supplies linearly from zero to their nominal levels over 100 ns. Hold the input low until 200 ns.
- Drive a 200 ns period with 1 ns edges and a 99 ns high plateau. Start with `P6` tied to the floating return. Raise it by 3.3 V relative to that return from 1,249 to 1,250 ns.
- Run for 2.4 µs with a 25 ps maximum step. Average the edges starting at 400 through 1,100 ns in Fast mode and 1,400 through 2,300 ns in Ultra-fast mode, spaced 100 ns apart.

</details>

## Paper

Yashodhan Moghe, Torsten Lehmann and Tim Piessens, “[Nanosecond Delay Floating High Voltage Level Shifters in a 0.35 μm HV-CMOS Technology](https://doi.org/10.1109/JSSC.2010.2091322),” *IEEE Journal of Solid-State Circuits*, vol. 46, no. 2, pp. 485–497, February 2011.

This design adapts **Fig. 9, p. 493**. Fig. 8 shows the preceding Fast topology. The authors measured silicon in a 0.35 μm process. The results above come from the 180 nm implementation with adapted device sizes and isolation connections.

<!-- moski-circuit-sha256 53148d466e4225a5e0b877c8e50cf64bde33706a026439eff1d7b5ab73f53b44 -->
