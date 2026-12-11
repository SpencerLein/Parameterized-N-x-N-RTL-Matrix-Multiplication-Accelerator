# Systolic-Matrix-Accelerator

An open-source, hardware accelerator implementing an 8-bit matrix multiplication data path scalable to NxN via systolic array architecture. Written in SystemVerilog, the design features pipelined processing elements (PEs) optimized for Multiply-Accumulate (MAC) operations, validated through automated synthesis and simulation toolflows.

## Systolic Array Matrix Multiplier

A parameterized NxN systolic-array matrix multipliter in SystemVerilog with signed 'DATA_WIDTH' -bit inputs (defaulted to 8) and '2*DATA_WIDTH + $clog2(ARRAY_N)' bit accumulators, making 18 bits at N=4 and 19 at N=8. Matrix core is built with 'generate' loops and an 'ARRAY_N' parameter to resize the entire array. 'ARRAY_N = 4' and 'ARRAY_N=8' have been tested in simulation and synthesis.

see[Limitations](#limitations) for synthesis tasks

Verified in simulation on Icarus Verilog and Verilator, and lint-clean under
`verilator -Wall`. Synthesized via `Yosys`.

---

## Architecture

Each processing element (PE) multiplies the data arriving from its left by the
weight arriving from above, adds the product to a local accumulator, and
forwards both operands (registered) to its right and bottom neighbours. There is
no global data bus.

```text
             col_in[0]   col_in[1]   col_in[2]   col_in[3]
                 |           |           |           |
                 v           v           v           v
row_in[0] --> [PE 0,0] --> [PE 0,1] --> [PE 0,2] --> [PE 0,3]
                 |           |           |           |
row_in[1] --> [PE 1,0] --> [PE 1,1] --> [PE 1,2] --> [PE 1,3]
                 |           |           |           |
row_in[2] --> [PE 2,0] --> [PE 2,1] --> [PE 2,2] --> [PE 2,3]
                 |           |           |           |
row_in[3] --> [PE 3,0] --> [PE 3,1] --> [PE 3,2] --> [PE 3,3]
```

The result `C = A x B` stays in the accumulators: PE(i,j) holds `C[i][j]`.
Nothing flows out of the array edges.

### Modules

| File | Purpose |
| `rtl/pe.sv` | Signed MAC with operand forwarding registers, async active-low reset, and a `clear` input |
| `rtl/systolic_array_top.sv` | Core `ARRAY_N x ARRAY_N` grid. Packed (flat) ports, exposes all accumulators on `row_out_flat` |
| `rtl/systolic_array_hw.sv` | Hardware-friendly wrapper: `busy`/`done` flags and a small read port (`rd_addr` -> `rd_data`) instead of the 288-bit result bus |

### Input skew

Operands must be fed with a diagonal skew. For `C = A x B` at cycle `t`
(`t = 0 .. 2*ARRAY_N-2`):

- row `i` carries `A[i][t-i]`
- column `j` carries `B[t-j][j]`
- anything outside `0 <= k < ARRAY_N` is 0

Hold `valid_in` high for those `2*ARRAY_N-1` cycles. Flat port packing: element
`k` is at bits `[k*DATA_WIDTH +: DATA_WIDTH]`; result `[r][c]` is at
`[(r*ARRAY_N+c)*ACC_W +: ACC_W]`.

### Using the hardware wrapper

1. Stream the skewed inputs with `valid_in` high.
2. Wait for `done` (sticky until the next `valid_in`).
3. Set `rd_addr = r*ARRAY_N + c` and read `rd_data` one clock later.

---

## Project structure

```text
docs/
  architecture.md             # system design & timing
rtl/
  pe.sv
  systolic_array_top.sv
  systolic_array_hw.sv
sim/
  tb_pe.sv                    # self-checking PE test (519 checks)
  tb_systolic_array_top.sv    # smoke test of the core; prints a matrix, does not check it
  tb_systolic_array_hw.sv     # self-checking A x B test via the wrapper
synth/
  constraints.sdc             # timing constraints (100 MHz target)
  synth.ys                    # Yosys synthesis script
Makefile
README.md
```

---

## Verification

| Testbench | What it checks |
| `tb_pe` | Reset, forwarding latency, accumulation, `clear` behaviour, signed corner cases, async reset, 500 random vectors against a reference model |
| `tb_systolic_array_hw` | Correctly skewed `A x B` against a software reference: `A x I`, hand-checkable matrices, signed extremes, 5 random matrices, run back-to-back using `clear` |
| `tb_systolic_array_top` | It feeds a fixed pattern and prints the result matrix; it does not compare against an expected value |

Each testbench prints `PASS` or `FAIL`.

### Running (Windows / Icarus Verilog)

```bat
iverilog -g2012 -o sim\sim_pe rtl\pe.sv sim\tb_pe.sv
vvp sim\sim_pe

iverilog -g2012 -o sim\sim_hw rtl\pe.sv rtl\systolic_array_top.sv rtl\systolic_array_hw.sv sim\tb_systolic_array_hw.sv
vvp sim\sim_hw

iverilog -g2012 -o sim\sim_out rtl\pe.sv rtl\systolic_array_top.sv sim\tb_systolic_array_top.sv
vvp sim\sim_out
```

### Running with `make` (Linux / macOS / WSL)

```text
make            # lint + all testbenches on Icarus and Verilator
make lint       # verilator -Wall
make iverilog   # all testbenches on Icarus
make verilator  # all testbenches on Verilator
make wave TB=tb_pe   # dump a VCD and open GTKWave
make clean
```

---

## Limitations

- Synthesized in Yosys, LUT counts and Fmax were not measured.
- Only N=4 and N=8 have been tested, but other sizes should also work.
