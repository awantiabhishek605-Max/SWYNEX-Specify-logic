# Task 01: Specify logic (simulated digital controller)

Fictional practice case. No real client, hardware or production system.

## Specification
One-bit inputs `reset`, `enable`, `input_a`, `input_b`; one-bit output `y`.

    y(next) = NOT reset AND enable AND input_a AND input_b

## Truth table
X means "don't care". The full 16-row table is in `outputs/truth-table.csv`.

| reset | enable | input_a | input_b | y after next rising clock edge |
|:-:|:-:|:-:|:-:|:-:|
| 1 | X | X | X | 0 |
| 0 | 0 | X | X | 0 |
| 0 | 1 | 0 | X | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 |

## Clock and reset assumptions
The supplied data has no clock and does not define reset behaviour. These are my design decisions.

| # | Decision | Reason |
|:-:|---|---|
| 1 | `y` is registered on the rising edge of one clock | One clean sampling point |
| 2 | Clock period is 10 ns, for simulation only | Arbitrary; no timing target was given |
| 3 | Reset is synchronous and active-high | Data rows with reset=1 give 0; synchronous keeps one timing rule |
| 4 | Priority is reset, then enable, then inputs | Reset must always force a known state |
| 5 | enable=0 clears `y` (it does not hold) | Rows with enable=0 expect 0 |
| 6 | Inputs change on the falling edge and are stable at the rising edge | Avoids races in simulation |
| 7 | `y` is unknown until the first rising edge | Apply reset for at least one edge at startup |

## Input rules
Every value must be 0 or 1. A missing or other value is rejected and never filled in.
This check is done by `scripts/run.py` before simulation. The hardware module itself does not detect bad values.

## Files
| Path | Content |
|---|---|
| `inputs/` | Unchanged copies of the supplied CSVs, plus `synthetic-test-inputs.csv` (made by me, labelled SYNTHETIC) |
| `rtl/controller.v` | Design |
| `tb/tb_controller.v` | Testbench |
| `scripts/run.py` | Checks inputs, runs the simulation, writes the outputs |
| `outputs/truth-table.csv` | Expected and simulated output for T01-T16 |
| `outputs/validation-results.csv` | The three required cases, in the template's format |
| `outputs/simulation-log.txt` | Evidence |
| `outputs/fault-injection-log.txt` | Shows the test catches a wrong design (one-time manual check) |
| `outputs/waveform.vcd` | Waveform of the practice-data run; open in GTKWave |

## How to reproduce
Needs Python 3 and Icarus Verilog (tested with Python 3.13 and Icarus 12.0). From this folder:

    python3 scripts/run.py

Workflow: `inputs/*.csv` -> input check -> Verilog simulation -> `outputs/`.

## Results
- 16/16 supplied rows match.
- R01-R03 confirm the registered output and synchronous reset.
- 3/3 validation cases pass. S02 and S03 pass because the bad input is rejected.
- In the deliberate fault test, T04 fails as expected.

Note: `test_id` T01-T03 in the validation file come from the template. They are not the `case_id` T01-T03 of the practice data; the evidence column points to S01-S03.

## Limitations
- Simulation only. No synthesis, timing analysis or FPGA test.
- The practice data cannot tell synchronous from asynchronous reset, or registered from combinational logic.
- No metastability protection or debouncing; inputs are assumed synchronous to the clock.
