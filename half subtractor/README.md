# Half Subtractor using Verilog

## Overview

A Half Subtractor is a combinational logic circuit used to subtract one binary bit from another.

Inputs:
- A (Minuend)
- B (Subtrahend)

Outputs:
- Difference
- Borrow

## Logic Equations

Difference = A XOR B

Borrow = A' AND B

## Truth Table

| A | B | Difference | Borrow |
|---|---|------------|--------|
|0|0|0|0|
|0|1|1|1|
|1|0|1|0|
|1|1|0|0|

## Files

- `half_subtractor.v` → Verilog design
- `half_subtractor_tb.v` → Testbench
- `simulation_result.png` → Simulation waveform

## Simulation

The design was simulated using ModelSim/GTKWave.

## How to Run

Compile:

```bash
iverilog -o hs half_subtractor.v half_subtractor_tb.v
```

Run:

```bash
vvp hs
```

Generate waveform:

```verilog
$dumpfile("half_subtractor.vcd");
$dumpvars(0, half_subtractor_tb);
```

Open waveform:

```bash
gtkwave half_subtractor.vcd
```

## Applications

- Digital arithmetic circuits
- ALUs (Arithmetic Logic Units)
- Binary subtraction
- Computer architecture
