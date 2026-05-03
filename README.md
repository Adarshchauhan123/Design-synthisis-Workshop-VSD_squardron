<p align="center">
  <img src="https://www.vlsisystemdesign.com/wp-content/uploads/2016/12/vsd_logo.jpg" alt="VSD Logo" width="200"/>
</p>

<h1 align="center">VSD Squadron — RTL Design & Synthesis Lab Report</h1>

<p align="center">
  <b>Hands-on labs covering RTL simulation, gate-level synthesis, timing libraries, and flip-flop design using open-source EDA tools on SkyWater 130nm PDK</b>
</p>

<p align="center">
  <a href="#module-1--rtl-simulation--synthesis"><img src="https://img.shields.io/badge/Module_1-RTL_Simulation_&_Synthesis-blueviolet?style=for-the-badge" alt="Module 1"/></a>
  <a href="#module-2--timing-libraries-hierarchical-synthesis--flop-styles"><img src="https://img.shields.io/badge/Module_2-Timing_Libs_&_Flops-blueviolet?style=for-the-badge" alt="Module 2"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tools-Icarus_Verilog_%7C_GTKWave_%7C_Yosys-informational?style=flat-square&logo=verilog" alt="Tools"/>
  <img src="https://img.shields.io/badge/PDK-SkyWater_130nm-orange?style=flat-square" alt="PDK"/>
  <img src="https://img.shields.io/badge/Platform-VSD_Squadron-red?style=flat-square" alt="Platform"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square" alt="Status"/>
</p>

---

## Overview

This repo captures the results of a **12-hour hands-on assessment** completed during the **VSD Squadron Internship**. Every lab walks through the standard ASIC front-end pipeline — writing Verilog RTL, simulating it, inspecting waveforms, and synthesizing gate-level netlists against real foundry cells.

| | |
|:---|:---|
| **Program** | VSD Squadron Internship — SoC Design & Synthesis |
| **Duration** | 12-hour lab (Module 1 + Module 2) |
| **Tools** | Icarus Verilog · GTKWave · Yosys 0.7 |
| **PDK** | SkyWater SKY130 (`sky130_fd_sc_hd__tt_025C_1v80.lib`) |
| **Platform** | Ubuntu VM (VirtualBox) |

---

## Quick Navigation

- [Module 1 — RTL Simulation & Synthesis](#module-1--rtl-simulation--synthesis)
  - [1.1 File Exploration](#11-file-exploration)
  - [1.2 Simulating a 2:1 MUX](#12-simulating-a-21-mux)
  - [1.3 Waveform Analysis](#13-waveform-analysis)
  - [1.4 RTL & Testbench Source](#14-rtl--testbench-source)
  - [1.5 Yosys — Loading the Library](#15-yosys--loading-the-library)
  - [1.6 Running Synthesis](#16-running-synthesis)
  - [1.7 Synthesized Schematic](#17-synthesized-schematic)
  - [1.8 Gate-Level Netlist](#18-gate-level-netlist)
- [Module 2 — Timing Libraries, Hierarchical Synthesis & Flop Styles](#module-2--timing-libraries-hierarchical-synthesis--flop-styles)
  - [2.1 Exploring the Liberty File](#21-exploring-the-liberty-file)
  - [2.2 Cell Definitions & Behavioral Models](#22-cell-definitions--behavioral-models)
  - [2.3 Timing Arcs & Delay Tables](#23-timing-arcs--delay-tables)
  - [2.4 Comparing Cell Flavors](#24-comparing-cell-flavors)
  - [2.5 Hierarchical Synthesis](#25-hierarchical-synthesis)
  - [2.6 Hierarchical Schematic](#26-hierarchical-schematic)
  - [2.7 Flat Synthesis & Comparison](#27-flat-synthesis--comparison)
  - [2.8 Sub-Module Synthesis](#28-sub-module-synthesis)
  - [2.9 Flip-Flop RTL Overview](#29-flip-flop-rtl-overview)
  - [2.10 Async Reset DFF — Simulation](#210-async-reset-dff--simulation)
  - [2.11 Sync Reset DFF — Simulation](#211-sync-reset-dff--simulation)
  - [2.12 Async Reset DFF — Synthesis](#212-async-reset-dff--synthesis)
  - [2.13 Async Set DFF — Synthesis](#213-async-set-dff--synthesis)
  - [2.14 Multiplier Optimization](#214-multiplier-optimization)
- [Toolchain Reference](#toolchain-reference)
- [Design File Index](#design-file-index)
- [Key Takeaways](#key-takeaways)
- [Acknowledgements](#acknowledgements)

---

## Toolchain Reference

All labs ran on a pre-configured VSD VM with the stack below. Here's the quick-reference for how each tool fits the pipeline:

| Tool | What It Does | Key Command |
|:---|:---|:---|
| **Icarus Verilog** | Compiles RTL + testbench → runs simulation → produces `.vcd` | `iverilog -o sim design.v tb.v && ./sim` |
| **GTKWave** | Opens `.vcd` files for visual signal inspection | `gtkwave tb_design.vcd` |
| **Yosys** | Reads RTL + Liberty `.lib` → synthesizes gate-level netlist | `read_verilog` → `synth` → `abc` → `show` / `write_verilog` |
| **SKY130 PDK** | Real 130nm cell library providing timing, area, and power data | `sky130_fd_sc_hd__tt_025C_1v80.lib` |

**Workshop directory layout:**
```
sky130RTLDesignAndSynthesisWorkshop/
├── my_lib/
│   ├── lib/
│   │   └── sky130_fd_sc_hd__tt_025C_1v80.lib
│   └── verilog_model/
│       └── primitives.v
└── verilog_files/
    ├── good_mux.v / tb_good_mux.v
    ├── multiple_modules.v
    ├── dff_asyncres.v / dff_async_set.v / dff_syncres.v
    └── mult_2.v / mult_8.v
```

---

## Design File Index

| File | Module | Type | What It Implements |
|:---|:---|:---|:---|
| `good_mux.v` | `good_mux` | Combinational | 2:1 MUX — output follows `i0` or `i1` based on `sel` |
| `multiple_modules.v` | `multiple_modules` | Hierarchical | Top module wiring an AND sub-module into an OR sub-module |
| `dff_asyncres.v` | `dff_asyncres` | Sequential | DFF with async active-high reset (resets to 0 immediately) |
| `dff_async_set.v` | `dff_async_set` | Sequential | DFF with async active-high set (sets to 1 immediately) |
| `dff_syncres.v` | `dff_syncres` | Sequential | DFF with sync reset (resets to 0 only on next clock edge) |
| `mult_2.v` | `mul2` | Combinational | ×2 multiplier — optimizes to zero gates (wire shift) |
| `mult_8.v` | `mult8` | Combinational | ×8 multiplier — optimizes to zero gates (wire shift) |

---

## Module 1 — RTL Simulation & Synthesis

> **Goal:** Take `good_mux.v` from behavioral Verilog all the way through simulation, waveform verification, and gate-level synthesis using Yosys + SKY130.

---

### 1.1 File Exploration

List the available designs and testbenches in the workshop directory:

```bash
cd /home/vsd/VLSI/sky130RTLDesignAndSynthesisWorkshop/verilog_files
ls
```

<p align="center">
  <img src="images/part_11.png" alt="File listing in verilog_files directory" width="100%"/>
</p>

> The directory ships with dozens of RTL files (`.v`) and matching testbenches (`tb_*.v`). For Module 1, the focus is `good_mux.v` and `tb_good_mux.v`.

---

### 1.2 Simulating a 2:1 MUX

Compile the design together with its testbench, then run the resulting executable to generate the waveform dump:

```bash
iverilog good_mux.v tb_good_mux.v
./a.out
# → VCD info: dumpfile tb_good_mux.vcd opened for output.
```

<p align="center">
  <img src="images/part21.png" alt="Compiling and running simulation" width="100%"/>
</p>

> Icarus Verilog produces `tb_good_mux.vcd` — every signal transition is recorded with nanosecond timestamps, ready for GTKWave.

---

### 1.3 Waveform Analysis

Open the `.vcd` in GTKWave and add all signals to the viewer:

```bash
gtkwave tb_good_mux.vcd
```

<p align="center">
  <img src="images/part22.png" alt="GTKWave opening with signal tree" width="100%"/>
</p>

<p align="center">
  <img src="images/part23.png" alt="GTKWave waveform showing MUX behavior" width="100%"/>
</p>

> **Reading the waveform:** When `sel = 0`, output `y` tracks `i0`. When `sel = 1`, `y` switches to follow `i1`. This confirms correct 2:1 MUX behavior.

---

### 1.4 RTL & Testbench Source

View both files side-by-side in `gvim`:

```bash
gvim tb_good_mux.v -o good_mux.v
```

<p align="center">
  <img src="images/part32.png" alt="Testbench and RTL source code in gvim" width="100%"/>
</p>

<details>
<summary><b>📄 RTL — <code>good_mux.v</code></b></summary>

```verilog
module good_mux (input i0, input i1, input sel, output reg y);
  always @ (*)
  begin
    if (sel)
      y <= i1;
    else
      y <= i0;
  end
endmodule
```
> Combinational 2:1 MUX using `always @(*)` — triggers on any input change.
</details>

<details>
<summary><b>📄 Testbench — <code>tb_good_mux.v</code></b></summary>

```verilog
`timescale 1ns / 1ps
module tb_good_mux;
  reg i0, i1, sel;
  wire y;

  good_mux uut (.sel(sel), .i0(i0), .i1(i1), .y(y));

  initial begin
    $dumpfile("tb_good_mux.vcd");
    $dumpvars(0, tb_good_mux);
    sel = 0; i0 = 0; i1 = 0;
    // Apply stimulus...
  end
endmodule
```
> Instantiates the DUT, drives stimulus, dumps all signals to a `.vcd` file.
</details>

---

### 1.5 Yosys — Loading the Library

Launch Yosys and import the SKY130 standard cell library:

```bash
yosys
yosys> read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center">
  <img src="images/part71.png" alt="Yosys invocation — banner and version" width="100%"/>
</p>

<p align="center">
  <img src="images/part72.png" alt="Reading the Sky130 liberty file" width="100%"/>
</p>

> Yosys loads the TT corner library (Typical process, 25°C, 1.80V) with **428 cell types** available for mapping.

---

### 1.6 Running Synthesis

Read the Verilog source and synthesize:

```bash
yosys> read_verilog good_mux.v
yosys> synth -top good_mux
```

<p align="center">
  <img src="images/part73.png" alt="Reading Verilog" width="100%"/>
</p>

<p align="center">
  <img src="images/part74.png" alt="Running synth -top good_mux" width="60%"/>
</p>

<p align="center">
  <img src="images/part75.png" alt="Synthesis statistics for good_mux" width="50%"/>
</p>

> Yosys infers the design as **1 MUX primitive** (`$_MUX_`). After technology mapping with `abc -liberty`, this maps to real SKY130 cells.

---

### 1.7 Synthesized Schematic

```bash
yosys> show
```

<p align="center">
  <img src="images/part76.png" alt="Synthesized netlist schematic" width="100%"/>
</p>

> The 2:1 MUX is implemented with three SKY130 cells — a clock inverter (`clkinv_1`), a NAND gate (`nand2_1`), and an OR-AND-Invert gate (`o21ai_0`) — realizing `y = (sel · i1) + (sel' · i0)`.

---

### 1.8 Gate-Level Netlist

Generate and inspect the structural Verilog:

```bash
yosys> write_verilog good_mux_netlist.v
yosys> !gvim good_mux_netlist.v
```

<p align="center">
  <img src="images/part91.png" alt="Writing the netlist file" width="60%"/>
</p>

<p align="center">
  <img src="images/part92.png" alt="Generated gate-level netlist source" width="100%"/>
</p>

<details>
<summary><b>📄 Generated Netlist — <code>good_mux_netlist.v</code></b></summary>

```verilog
/* Generated by Yosys 0.7 */
module good_mux(i0, i1, sel, y);
  wire _0_, _1_, _2_, _3_, _4_, _5_;
  input i0, i1, sel;
  output y;

  sky130_fd_sc_hd__clkinv_1 _6_ (.A(_0_), .Y(_4_));
  sky130_fd_sc_hd__nand2_1 _7_ (.A(_1_), .B(_2_), .Y(_5_));
  sky130_fd_sc_hd__o21ai_0 _8_ (.A1(_2_), .A2(_4_), .B1(_5_), .Y(_3_));

  assign _0_ = i0;
  assign _1_ = i1;
  assign _2_ = sel;
  assign y   = _3_;
endmodule
```
</details>

> This netlist is functionally equivalent to the original RTL but expressed entirely in SKY130 standard cells — ready for place-and-route or gate-level simulation.

---

## Module 2 — Timing Libraries, Hierarchical Synthesis & Flop Styles

> **Goal:** Dig into the SKY130 `.lib` internals, compare hierarchical vs. flat synthesis, explore async/sync flip-flop coding styles, and see how Yosys optimizes trivial arithmetic.

---

### 2.1 Exploring the Liberty File

Open the library file and examine its header:

```bash
gvim ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center">
  <img src="images/lib_1.png" alt="Opening the .lib file" width="100%"/>
</p>

<p align="center">
  <img src="images/lib_2.png" alt="Liberty file header — technology, units, conditions" width="100%"/>
</p>

> **Key parameters:** CMOS technology, table-lookup delay model, timing in `ns`, capacitance in `pF`, operating at the `tt_025C_1v80` corner.

---

### 2.2 Cell Definitions & Behavioral Models

Each cell entry includes a boolean function and leakage power for every input combination:

<p align="center">
  <img src="images/lib_4.png" alt="Cell definition — a2111o" width="100%"/>
</p>

> Example: `sky130_fd_sc_hd__a2111o` implements `X = ((A1 & A2) | B1 | C1 | D1)`. The `.lib` encodes per-input-state leakage for accurate power estimation.

---

### 2.3 Timing Arcs & Delay Tables

<p align="center">
  <img src="images/lib_5.png" alt="Timing data — NLDM lookup tables" width="100%"/>
</p>

> Each cell has 2D NLDM tables for `cell_rise`, `cell_fall`, `rise_transition`, and `fall_transition`, indexed by input slew × output load capacitance. These drive accurate static timing analysis.

---

### 2.4 Comparing Cell Flavors

<p align="center">
  <img src="images/lib_6.png" alt="Comparing and2_0 vs and2_2 vs and2_4" width="100%"/>
</p>

> **Trade-off in action:** `and2_0` (area 6.256, leak 0.0019 nW) is the smallest/slowest. `and2_4` (area 8.758, leak 0.0045 nW) is the largest/fastest. The synthesizer picks the right flavor based on timing constraints.

---

### 2.5 Hierarchical Synthesis

Synthesize `multiple_modules.v` which instantiates `sub_module1` (AND) and `sub_module2` (OR):

```bash
yosys> read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> read_verilog multiple_modules.v
yosys> synth -top multiple_modules
```

<p align="center">
  <img src="images/hier_1.png" alt="Reading multiple_modules.v" width="100%"/>
</p>

<p align="center">
  <img src="images/hier_3.png" alt="Hierarchical synthesis statistics" width="100%"/>
</p>

> Yosys preserves the module boundaries: `sub_module1` maps to 1 `$_AND_`, `sub_module2` maps to 1 `$_OR_`, and the top contains 2 cells total.

---

### 2.6 Hierarchical Schematic

```bash
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show multiple_modules
```

<p align="center">
  <img src="images/hier_5.png" alt="Yosys hierarchical schematic" width="100%"/>
</p>

> Sub-module boundaries are intact — `u1 (sub_module1)` and `u2 (sub_module2)` appear as distinct blocks connected by `net1`.

---

### 2.7 Flat Synthesis & Comparison

After running `flatten`, all module hierarchy dissolves into a single level:

<p align="center">
  <img src="images/hier_6.png" alt="Flat netlist code" width="100%"/>
</p>

<p align="center">
  <img src="images/hier_8.png" alt="Flat synthesis schematic" width="100%"/>
</p>

> **Flat result:** No sub-module boundaries remain. The OR gate is implemented as `NAND(INV(a), INV(b))` — Yosys avoids stacked PMOS (NOR) since it's slower in CMOS.

| Aspect | Hierarchical | Flat |
|:---|:---|:---|
| Module boundaries | Preserved | Dissolved |
| Readability | Better for large designs | Single-level view |
| Optimization | Per-module | Cross-module (global) |
| Best for | IP reuse, debug | Final area/timing push |

---

### 2.8 Sub-Module Synthesis

Yosys can also synthesize individual sub-modules in isolation:

<p align="center">
  <img src="images/hier_7.png" alt="Sub-module level synthesis" width="70%"/>
</p>

> Useful for very large designs or when the same sub-module is instantiated many times — synthesize once, reuse the netlist.

---

### 2.9 Flip-Flop RTL Overview

Three DFF coding styles are explored — async reset, async set, and sync reset:

<p align="center">
  <img src="images/flop_1.png" alt="All flip-flop coding styles side-by-side" width="100%"/>
</p>

<details>
<summary><b>📄 Async Reset DFF — <code>dff_asyncres.v</code></b></summary>

```verilog
module dff_asyncres (input clk, input async_reset, input d, output reg q);
  always @ (posedge clk, posedge async_reset)
  begin
    if (async_reset)
      q <= 1'b0;      // Resets immediately — no clock needed
    else
      q <= d;
  end
endmodule
```
</details>

<details>
<summary><b>📄 Async Set DFF — <code>dff_async_set.v</code></b></summary>

```verilog
module dff_async_set (input clk, input async_set, input d, output reg q);
  always @ (posedge clk, posedge async_set)
  begin
    if (async_set)
      q <= 1'b1;      // Sets to 1 immediately
    else
      q <= d;
  end
endmodule
```
</details>

<details>
<summary><b>📄 Sync Reset DFF — <code>dff_syncres.v</code></b></summary>

```verilog
module dff_syncres (input clk, input sync_reset, input d, output reg q);
  always @ (posedge clk)
  begin
    if (sync_reset)
      q <= 1'b0;      // Resets only on the next rising clock edge
    else
      q <= d;
  end
endmodule
```
</details>

> **The key difference:** Async reset/set appears in the sensitivity list alongside `clk`, so it takes effect immediately. Sync reset is evaluated only inside the clocked block.

---

### 2.10 Async Reset DFF — Simulation

```bash
iverilog dff_asyncres.v tb_dff_asyncres.v
./a.out
gtkwave tb_dff_asyncres.vcd
```

<p align="center">
  <img src="images/flop_5.png" alt="GTKWave — async reset DFF waveform" width="100%"/>
</p>

> When `async_reset` goes HIGH, `q` drops to `0` **instantly** — no waiting for the clock. When deasserted, `q` resumes tracking `d` on each rising edge. ✅

---

### 2.11 Sync Reset DFF — Simulation

```bash
iverilog dff_syncres.v tb_dff_syncres.v
./a.out
gtkwave tb_dff_syncres.vcd
```

<p align="center">
  <img src="images/flop_6.png" alt="GTKWave — sync reset DFF waveform" width="100%"/>
</p>

> When `sync_reset` goes HIGH, `q` doesn't change until the **next rising clock edge** — confirming synchronous behavior. ✅

---

### 2.12 Async Reset DFF — Synthesis

```bash
yosys> read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> read_verilog dff_asyncres.v
yosys> synth -top dff_asyncres
yosys> dfflibmap -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show
```

<p align="center">
  <img src="images/flop_7.png" alt="Reading and synthesizing dff_asyncres" width="80%"/>
</p>

<p align="center">
  <img src="images/flop_8.png" alt="Synthesis statistics — $_DFF_PP0_" width="80%"/>
</p>

<p align="center">
  <img src="images/flop_9.png" alt="Synthesized schematic — dfrtp_1 with RESET_B" width="100%"/>
</p>

> Yosys infers `$_DFF_PP0_` and maps it to **`sky130_fd_sc_hd__dfrtp_1`** (DFF with active-low reset). An inverter is automatically inserted to convert the active-high RTL reset to the cell's active-low `RESET_B` pin.

---

### 2.13 Async Set DFF — Synthesis

<p align="center">
  <img src="images/flop_10.png" alt="Synthesized schematic — dff_async_set with dfstp_2" width="100%"/>
</p>

> Maps to **`sky130_fd_sc_hd__dfstp_2`** (DFF with active-low set). Again, an inverter bridges the active-high RTL signal to the cell's `SET_B` pin.

---

### 2.14 Multiplier Optimization

Yosys recognizes power-of-2 multiplications as simple bit shifts and eliminates all logic:

**`mul2` — Multiply by 2:**

<p align="center">
  <img src="images/flop_12.png" alt="mul2 synthesis — zero cells" width="100%"/>
</p>

> `a * 2` = `{a, 1'b0}` (left-shift by 1). **Zero gates needed** — pure wire routing.

**`mult8` — Multiply by 8:**

<p align="center">
  <img src="images/flop_13.png" alt="mult8 synthesis — zero cells" width="100%"/>
</p>

> `a * 8` = `{a, 3'b000}` (left-shift by 3). Again **zero gates** — the synthesizer is smart enough to turn this into wiring.

---

## Key Takeaways

1. **Simulation ≠ Synthesis.** Code can simulate perfectly but fail synthesis if it uses non-synthesizable constructs (`#delay`, `initial` in DUT, etc.). Always do both.

2. **Cell selection depends on coding style.** Async reset → `dfrtp` (dedicated reset pin). Sync reset → `dfxtp` + MUX at D input. The RTL you write directly controls which silicon cell gets used.

3. **Zero-cost arithmetic exists.** Multiplying by powers of 2 synthesizes to pure wiring — no gates, no area, no power.

4. **Hierarchical vs. Flat is a real trade-off.** Hierarchy helps debugging and IP reuse; flattening enables cross-module optimization. Both produce identical results for small designs.

5. **The `.lib` drives everything.** Cell flavors (slow/medium/fast) let the synthesizer balance setup time (needs fast cells) against hold time (needs slow cells). The library name (`tt_025C_1v80`) encodes the exact PVT corner.

6. **CMOS prefers NAND over NOR.** Stacked PMOS (used in NOR) is slow — Yosys implements OR as `NAND(INV, INV)` for better performance.

---

## Acknowledgements

- **[Kunal Ghosh](https://github.com/kunalg123)** — Co-founder, VSD Corp. Pvt. Ltd.
- **[VSD Squadron Program](https://www.vlsisystemdesign.com/)** — Workshop platform and lab environment
- **[SkyWater PDK](https://github.com/google/skywater-pdk)** — Open-source 130nm PDK by Google & SkyWater
- **[Yosys](https://github.com/YosysHQ/yosys)** — Open-source RTL synthesis by Clifford Wolf
- **[Icarus Verilog](http://iverilog.icarus.com/)** — Open-source Verilog simulator
- **[GTKWave](http://gtkwave.sourceforge.net/)** — Open-source waveform viewer

---

<p align="center">
  <b>Built with: Icarus Verilog · GTKWave · Yosys 0.7 · SkyWater SKY130 PDK · Ubuntu (VSD VM)</b>
</p>

<p align="center">
  <i>VSD Squadron Internship Assessment — 12-Hour Lab · All work performed on the official VSD workshop VM</i>
</p>

<p align="center">
  <b>⭐ If this was helpful, please star the repo!</b>
</p>
