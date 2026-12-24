# Portable schematic

Open [circuit.json](circuit.json) to inspect the connections, pin locations and routing. Start at **C1** and follow each child reference to its cell definition.

Process node: **180 nm**.

## Hierarchy

| Cell | Ports | Local instances | Wire paths | Children |
| --- | ---: | ---: | ---: | --- |
| C1 | 7 | 20 | 259 | C2 × 3, C3 × 2, C4 × 2, C5 × 1, C6 × 2 |
| C2 | 5 | 2 | 38 | — |
| C3 | 5 | 2 | 38 | — |
| C4 | 6 | 4 | 70 | — |
| C5 | 7 | 6 | 101 | — |
| C6 | 6 | 6 | 107 | — |

Counts cover each cell definition once. Port and net numbers are local to each cell.
Instance numbers are unique across the design.

## Local mapping

Choose the local symbols in Moski. Check terminal positions and electrical roles before using the rebuilt schematic.

| Block | Terminals | Instances |
| --- | ---: | ---: |
| B1 | 5 | 2 |
| B2 | 5 | 2 |
| B3 | 6 | 12 |
| B4 | 6 | 14 |

A block represents a source symbol with anonymized terminals. A stand-in symbol preserves connections only.

Dimensions are available for 30 of 30 leaf instances. Widths are per finger. Lengths and widths use nanometres.

This snapshot omits source names, original symbols, model choices, device expressions and annotations. Verify the mapping and simulate locally before relying on electrical performance.
