
## How it works

This project implements a 1-bit full adder using
digital logic gates.

The circuit was developed as part of the IEEE
Open Silicon Bootcamp 2026 at the Instituto
Tecnologico Superior de Coatzacoalcos (ITESCO),
Mexico.

The design has three inputs:

- ui[0]: A
- ui[1]: B
- ui[2]: Cin (Carry-in)

And two outputs:

- uo[0]: Sum
- uo[1]: Cout (Carry-out)

The circuit uses two XOR gates, two AND gates
and one OR gate.

Boolean equations:

- Sum = A XOR B XOR Cin
- Cout = (A AND B) OR (Cin AND (A XOR B))

This is a combinational circuit and does not
require a clock signal.

## How to test

Apply all possible binary combinations to
inputs A, B and Cin.

Observe the Sum and Carry-out outputs and
compare them with the following truth table.

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

## External hardware

- Three digital input switches.
- Two LEDs to observe the outputs.
- Two current-limiting resistors.
- Tiny Tapeout demonstration board.
