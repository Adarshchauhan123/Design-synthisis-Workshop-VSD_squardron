<h1 align="center">VSD Squadron — RTL Design & Synthesis Lab Report</h1>
<p align="center"><b>Hands-on labs covering RTL simulation, gate-level synthesis, timing libraries & flip-flop design<br>Open-source EDA tools on SkyWater 130nm PDK</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Tools-Icarus_Verilog_%7C_GTKWave_%7C_Yosys-informational?style=flat-square&logo=verilog"/>
  <img src="https://img.shields.io/badge/PDK-SkyWater_130nm-orange?style=flat-square"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square"/>
</p>

---

## Overview

This repo documents a **12-hour hands-on assessment** from the **VSD Squadron Internship**, walking through the complete ASIC front-end pipeline:

```mermaid
flowchart LR
    A["📝 RTL Design\n(.v files)"] -->|iverilog| B["🧪 Simulation\n(.vcd output)"]
    B -->|gtkwave| C["📊 Waveform\nVerification"]
    A -->|Yosys + .lib| D["⚙️ Synthesis"]
    D --> E["📋 Gate-Level\nNetlist"]
    E --> F["✅ GLS\nVerification"]
    style A fill:#6C3483,stroke:#4A235A,color:#fff
    style B fill:#2471A3,stroke:#1A5276,color:#fff
    style C fill:#1ABC9C,stroke:#148F77,color:#fff
    style D fill:#E67E22,stroke:#CA6F1E,color:#fff
    style E fill:#E74C3C,stroke:#CB4335,color:#fff
    style F fill:#27AE60,stroke:#1E8449,color:#fff
```

| | |
|:---|:---|
| **Program** | VSD Squadron Internship — SoC Design & Synthesis |
| **Duration** | 12-hour lab |
| **Tools** | Icarus Verilog · GTKWave · Yosys 0.7 |
| **PDK** | SkyWater SKY130 (`sky130_fd_sc_hd__tt_025C_1v80.lib`) |
| **Platform** | Ubuntu VM (VirtualBox) |

### Why Each File Type Matters

| Extension | Role | Why It's Needed |
|:---|:---|:---|
| `.v` | RTL Design / Testbench | Primary input — describes hardware behavior. Design files model the circuit; testbench files (`tb_*`) generate stimulus. |
| `.vcd` | Simulation Output | Records every signal transition with timestamps. Without this, GTKWave has nothing to display. |
| `.lib` | Standard Cell Library | Contains timing, area, and power data for real foundry cells. Maps RTL operators to physical gates. |

```
design.v + tb_design.v  →  iverilog  →  a.out  →  ./a.out  →  design.vcd  →  GTKWave
design.v                →  Yosys + sky130.lib   →  gate_level_netlist.v  +  schematic
```

> **Key insight:** RTL Simulation proves the design *works*. RTL Synthesis proves the design *builds*. Both are essential — an RTL can simulate successfully but fail to synthesize due to non-synthesizable constructs (`#delay`, `initial` in DUT, etc.).

### Toolchain

| Tool | What It Does | Key Command |
|:---|:---|:---|
| **Icarus Verilog** | Compiles RTL + testbench → runs simulation → produces `.vcd` | `iverilog -o sim design.v tb.v && ./sim` |
| **GTKWave** | Opens `.vcd` files for visual signal inspection | `gtkwave tb_design.vcd` |
| **Yosys** | Reads RTL + Liberty `.lib` → synthesizes gate-level netlist | `read_verilog` → `synth` → `abc` → `show` |
| **SKY130 PDK** | Real 130nm cell library with timing, area, power data | `sky130_fd_sc_hd__tt_025C_1v80.lib` |

### File Index

| File | Module | Type | Function |
|:---|:---|:---|:---|
| `good_mux.v` | `good_mux` | Combinational | 2:1 MUX — selects `i0`/`i1` via `sel` |
| `multiple_modules.v` | `multiple_modules` | Hierarchical | AND + OR sub-modules |
| `dff_asyncres.v` | `dff_asyncres` | Sequential | DFF with async reset |
| `dff_async_set.v` | `dff_async_set` | Sequential | DFF with async set |
| `dff_syncres.v` | `dff_syncres` | Sequential | DFF with sync reset |
| `mult_2.v` | `mul2` | Combinational | ×2 — zero gate optimization |
| `mult_8.v` | `mult8` | Combinational | ×9 — zero gate optimization |

---

## Lab 1 — 2:1 Multiplexer (`good_mux`)

### RTL Design

```verilog
// good_mux.v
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

**Code walkthrough:**
- `always @(*)` — The `*` is a wildcard sensitivity list, triggering on **any** input change. This is the correct way to code combinational logic. Using `always @(sel)` would ignore changes on `i0`/`i1`, causing a simulation-synthesis mismatch.
- `output reg y` — Despite being combinational, `y` is declared `reg` because it's assigned inside an `always` block. No flip-flop is inferred since the sensitivity list is `@(*)`.
- The `if-else` maps directly to a MUX primitive during synthesis.

### Testbench

```verilog
// tb_good_mux.v
`timescale 1ns / 1ps
module tb_good_mux;
  reg i0, i1, sel;
  wire y;

  good_mux uut (.sel(sel), .i0(i0), .i1(i1), .y(y));

  initial begin
    $dumpfile("tb_good_mux.vcd");
    $dumpvars(0, tb_good_mux);
    sel = 0; i0 = 0; i1 = 0;
    #300 $finish;
  end

  always #75 sel = ~sel;  // sel toggles every 75 ns
  always #10 i0 = ~i0;   // i0 toggles every 10 ns (fastest)
  always #55 i1 = ~i1;   // i1 toggles every 55 ns
endmodule
```

The three inputs toggle at different frequencies to ensure all combinations of `{sel, i0, i1}` are covered in the 300 ns window.

### Simulation & Waveform

```bash
iverilog good_mux.v tb_good_mux.v
./a.out
gtkwave tb_good_mux.vcd
```

<p align="center"><img src="images/part21.png" alt="Simulation output" width="100%"/></p>
<p align="center"><img src="images/part22.png" alt="GTKWave signal tree" width="100%"/></p>
<p align="center"><img src="images/part23.png" alt="MUX waveform" width="100%"/></p>

> **Result:** When `sel=0` → `y` follows `i0`. When `sel=1` → `y` follows `i1`. No glitches or undefined states. ✅

### Synthesis

```bash
yosys
yosys> read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> read_verilog good_mux.v
yosys> synth -top good_mux
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show
yosys> write_verilog -noattr good_mux_netlist.v
```

<p align="center"><img src="images/part71.png" alt="Yosys launch" width="100%"/></p>
<p align="center"><img src="images/part72.png" alt="Liberty file loaded" width="100%"/></p>
<p align="center"><img src="images/part73.png" alt="Read verilog" width="100%"/></p>
<p align="center"><img src="images/part75.png" alt="Synthesis stats" width="50%"/></p>

> Yosys infers **1 MUX primitive** (`$_MUX_`). After `abc -liberty`, it maps to real SKY130 cells.

### Synthesized Schematic

<p align="center"><img src="images/part76.png" alt="Netlist schematic" width="100%"/></p>

> Implemented with 3 cells: `clkinv_1` + `nand2_1` + `o21ai_0` → realizes `y = (sel·i1) + (sel'·i0)`.

### Gate-Level Netlist

<p align="center"><img src="images/part91.png" alt="Write netlist" width="60%"/></p>
<p align="center"><img src="images/part92.png" alt="Netlist source" width="100%"/></p>

<details>
<summary><b>📄 good_mux_netlist.v</b></summary>

```verilog
module good_mux(i0, i1, sel, y);
  wire _0_, _1_, _2_, _3_, _4_, _5_;
  input i0, i1, sel; output y;
  sky130_fd_sc_hd__clkinv_1 _6_ (.A(_0_), .Y(_4_));
  sky130_fd_sc_hd__nand2_1 _7_ (.A(_1_), .B(_2_), .Y(_5_));
  sky130_fd_sc_hd__o21ai_0 _8_ (.A1(_2_), .A2(_4_), .B1(_5_), .Y(_3_));
  assign _0_ = i0; assign _1_ = i1;
  assign _2_ = sel; assign y = _3_;
endmodule
```
</details>

---

## Lab 2 — Multiple Modules: Hierarchy vs Flatten vs Submodule

This lab demonstrates three distinct synthesis strategies for the same design.

### RTL Design

```verilog
// multiple_modules.v
module sub_module2 (input a, input b, output y);
  assign y = a | b;   // OR gate
endmodule

module sub_module1 (input a, input b, output y);
  assign y = a & b;   // AND gate
endmodule

module multiple_modules (input a, input b, input c, output y);
  wire net1;
  sub_module1 u1 (.a(a), .b(b), .y(net1));  // net1 = a&b
  sub_module2 u2 (.a(net1), .b(c), .y(y));  // y = net1|c = (a&b)|c
endmodule
```

**Code walkthrough:**
- `sub_module1` implements AND, `sub_module2` implements OR, both using `assign`.
- Top module wires them: `y = (a & b) | c`.
- Intentionally structured as hierarchy to show how Yosys handles module boundaries.

### Testbench

```verilog
// tb_multiple_modules.v
`timescale 1ns / 1ps
module tb_multiple_modules;
  reg a, b, c;
  wire y;

  multiple_modules uut (.a(a), .b(b), .c(c), .y(y));

  initial begin
    $dumpfile("tb_multiple_modules.vcd");
    $dumpvars(0, tb_multiple_modules);
    a = 0; b = 0; c = 0;
    #300 $finish;
  end

  always #10 a = ~a;
  always #55 b = ~b;
  always #75 c = ~c;
endmodule
```

### Hierarchical Synthesis

```bash
yosys> read_verilog multiple_modules.v
yosys> synth -top multiple_modules
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show multiple_modules
```

<p align="center"><img src="images/hier_1.png" alt="Reading multiple_modules" width="100%"/></p>
<p align="center"><img src="images/hier_3.png" alt="Hierarchical stats" width="100%"/></p>
<p align="center"><img src="images/hier_5.png" alt="Hierarchical schematic" width="100%"/></p>

> Module boundaries preserved — `u1` and `u2` are distinct blocks. Advantages: incremental synthesis, IP protection, multi-engineer workflows, reusable modules.

### Flat Synthesis

After `flatten`, all hierarchy dissolves into primitive cells:

```mermaid
flowchart LR
    subgraph Hierarchical
        S1["sub_module1\n(AND)"] --> N["net1"] --> S2["sub_module2\n(OR)"]
    end
    subgraph Flat
        I1["a"] --> G1["AND"] --> G2["OR as\nNAND+INV"] --> O["y"]
        I2["b"] --> G1
        I3["c"] --> G2
    end
    style S1 fill:#3498DB,stroke:#2471A3,color:#fff
    style S2 fill:#3498DB,stroke:#2471A3,color:#fff
    style G1 fill:#E74C3C,stroke:#CB4335,color:#fff
    style G2 fill:#E74C3C,stroke:#CB4335,color:#fff
```

<p align="center"><img src="images/hier_8.png" alt="Flat schematic" width="100%"/></p>

| Aspect | Hierarchical | Flat |
|:---|:---|:---|
| Module boundaries | Preserved | Dissolved |
| Optimization | Per-module | Cross-module |
| Best for | IP reuse, debug | Final area/timing push |

> In flat mode, OR becomes `NAND(INV, INV)` — CMOS avoids stacked PMOS (NOR is slow).

### Sub-Module Synthesis

<p align="center"><img src="images/hier_7.png" alt="Sub-module synthesis" width="70%"/></p>

> Synthesize only `sub_module1` via `synth -top sub_module1`. Useful for large designs or when the same module is reused across multiple top-levels.

---

## Timing Library (`.lib`) Exploration

### Opening the Liberty File

```bash
gvim ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center"><img src="images/lib_1.png" alt="Opening .lib" width="100%"/></p>
<p align="center"><img src="images/lib_2.png" alt="Library header" width="100%"/></p>

> **Library:** `sky130_fd_sc_hd` | **Corner:** TT (Typical), 25°C, 1.80V | **Delay model:** NLDM (table lookup)

The library name decodes as: `sky130` (130nm process) · `fd_sc_hd` (foundry, standard cell, high density) · `tt` (typical-typical corner) · `025C` (25°C) · `1v80` (1.80V supply).

### Cell Definitions

<p align="center"><img src="images/lib_4.png" alt="Cell definition" width="100%"/></p>

> Each cell has a boolean function + leakage power per input state. Example: `a2111o` → `X = ((A1 & A2) | B1 | C1 | D1)`.

### Timing Arcs & Delay Tables

<p align="center"><img src="images/lib_5.png" alt="NLDM tables" width="100%"/></p>

> 2D NLDM lookup tables for `cell_rise`/`cell_fall`/`rise_transition`/`fall_transition` indexed by input slew × output capacitance.

### Comparing Cell Flavors

<p align="center"><img src="images/lib_6.png" alt="and2 variants" width="100%"/></p>

```mermaid
flowchart TD
    A["Cell Flavor Trade-off"] --> B{"Wider Transistors?"}
    B -->|Yes| C["✅ Low Delay\n❌ More Area\n❌ More Power"]
    B -->|No| D["❌ More Delay\n✅ Less Area\n✅ Less Power"]
    style A fill:#2C3E50,stroke:#1A252F,color:#fff
    style B fill:#8E44AD,stroke:#6C3483,color:#fff
    style C fill:#E74C3C,stroke:#CB4335,color:#fff
    style D fill:#27AE60,stroke:#1E8449,color:#fff
```

> `and2_0` (6.256 area) → smallest/slowest. `and2_4` (8.758 area) → largest/fastest. The synthesizer picks the right flavor based on timing constraints — fast cells for setup, slow cells for hold.

---

## Lab 3 — D Flip-Flops (Three Reset/Set Variants)

Sequential logic is fundamentally different from combinational — flip-flops hold **state** between clock cycles. The reset/set coding style directly determines which silicon cell Yosys selects.

```mermaid
flowchart TD
    subgraph "Why Flip-Flops?"
        C1["Combinational\nLogic"] -->|"Glitchy output"| C2["Combinational\nLogic"]
    end
    subgraph "Solution"
        C3["Combinational\nLogic"] --> FF["D Flip-Flop\n(Stabilizer)"] --> C4["Combinational\nLogic"]
    end
    style C1 fill:#E74C3C,stroke:#CB4335,color:#fff
    style C2 fill:#E74C3C,stroke:#CB4335,color:#fff
    style C3 fill:#27AE60,stroke:#1E8449,color:#fff
    style FF fill:#3498DB,stroke:#2471A3,color:#fff
    style C4 fill:#27AE60,stroke:#1E8449,color:#fff
```

### 3.1 Async Reset DFF

```verilog
// dff_asyncres.v
module dff_asyncres (input clk, input async_reset, input d, output reg q);
  always @ (posedge clk, posedge async_reset)
  begin
    if (async_reset)
      q <= 1'b0;   // Resets immediately — no clock needed
    else
      q <= d;
  end
endmodule
```

- `always @(posedge clk, posedge async_reset)` — Two events in the sensitivity list. The block fires on **either** clock or reset edge. This is asynchronous control.
- When `async_reset` goes high, `q` is forced to 0 **instantly**, regardless of clock state.

```verilog
// tb_dff_asyncres.v
`timescale 1ns / 1ps
module tb_dff_asyncres;
  reg clk, async_reset, d;
  wire q;

  dff_asyncres uut (.clk(clk), .async_reset(async_reset), .d(d), .q(q));

  initial begin
    $dumpfile("tb_dff_asyncres.vcd");
    $dumpvars(0, tb_dff_asyncres);
    clk = 0; async_reset = 1; d = 0;
    #3000 $finish;
  end

  always #10 clk = ~clk;            // 20 ns period
  always #23 d = ~d;                // async data
  always #547 async_reset = ~async_reset;  // long reset pulses
endmodule
```

**Simulation:**

<p align="center"><img src="images/flop_5.png" alt="Async reset waveform" width="100%"/></p>

> `async_reset` HIGH → `q` drops to 0 **instantly**, mid-cycle, no clock needed. ✅

**Synthesis:**

<p align="center"><img src="images/flop_7.png" alt="Synth dff_asyncres" width="80%"/></p>
<p align="center"><img src="images/flop_8.png" alt="Stats" width="80%"/></p>
<p align="center"><img src="images/flop_9.png" alt="Schematic — dfrtp_1" width="100%"/></p>

> Maps to `sky130_fd_sc_hd__dfrtp_1` — DFF with async reset. Inverter auto-inserted to bridge active-high reset → active-low `RESET_B`. No extra logic needed — reset is built into the cell.

---

### 3.2 Async Set DFF

```verilog
// dff_async_set.v
module dff_async_set (input clk, input async_set, input d, output reg q);
  always @ (posedge clk, posedge async_set)
  begin
    if (async_set)
      q <= 1'b1;   // Sets to 1 immediately
    else
      q <= d;
  end
endmodule
```

```verilog
// tb_dff_async_set.v
`timescale 1ns / 1ps
module tb_dff_async_set;
  reg clk, async_set, d;
  wire q;

  dff_async_set uut (.clk(clk), .async_set(async_set), .d(d), .q(q));

  initial begin
    $dumpfile("tb_dff_async_set.vcd");
    $dumpvars(0, tb_dff_async_set);
    clk = 0; async_set = 1; d = 0;
    #3000 $finish;
  end

  always #10 clk = ~clk;
  always #23 d = ~d;
  always #547 async_set = ~async_set;
endmodule
```

**Synthesis:**

<p align="center"><img src="images/flop_10.png" alt="Schematic — dfstp_2" width="100%"/></p>

> Maps to `sky130_fd_sc_hd__dfstp_2` — DFF with async set (`s` = set in the suffix). Inverter bridges active-high → `SET_B`.

---

### 3.3 Sync Reset DFF

```verilog
// dff_syncres.v
module dff_syncres (input clk, input sync_reset, input d, output reg q);
  always @ (posedge clk)   // ← ONLY clock in sensitivity list
  begin
    if (sync_reset)
      q <= 1'b0;   // Resets only on next clock edge
    else
      q <= d;
  end
endmodule
```

- `always @(posedge clk)` — Only the clock edge triggers the block. The reset is evaluated **inside** the clocked block, making it synchronous.
- Even if `sync_reset` goes high mid-cycle, `q` only changes at the **next rising edge**.

```verilog
// tb_dff_syncres.v
`timescale 1ns / 1ps
module tb_dff_syncres;
  reg clk, sync_reset, d;
  wire q;

  dff_syncres uut (.clk(clk), .sync_reset(sync_reset), .d(d), .q(q));

  initial begin
    $dumpfile("tb_dff_syncres.vcd");
    $dumpvars(0, tb_dff_syncres);
    clk = 0; sync_reset = 0; d = 0;
    #3000 $finish;
  end

  always #10 clk = ~clk;
  always #23 d = ~d;
  always #113 sync_reset = ~sync_reset;
endmodule
```

**Simulation:**

<p align="center"><img src="images/flop_6.png" alt="Sync reset waveform" width="100%"/></p>

> `sync_reset` HIGH → `q` resets only at the **next rising clock edge**. ✅

**Synthesis:**
> Maps to `sky130_fd_sc_hd__dfxtp_1` (simple DFF, **no** dedicated reset pin) + a MUX at the D input selecting between `d` and `1'b0` based on `sync_reset`. This uses one more cell than async variants.

### Three-Way DFF Comparison

| Feature | Async Reset | Async Set | Sync Reset |
|:---|:---|:---|:---|
| **Sensitivity list** | `posedge clk, posedge reset` | `posedge clk, posedge set` | `posedge clk` only |
| **SKY130 cell** | `dfrtp_1` | `dfstp_1` | `dfxtp_1` + MUX |
| **Reset action** | `q → 0` immediately | `q → 1` immediately | `q → 0` on next clock edge |
| **Extra logic?** | No (built into cell) | No (built into cell) | Yes (MUX at D input) |

---

## Lab 4 — Special Case Arithmetic: Multiply by 2 and Multiply by 9

### Multiply by 2

```verilog
// mult_2.v
module mul2 (input [2:0] a, output [3:0] y);
  assign y = a * 2;
endmodule
```

**Why zero gates?** Multiplying by 2 in binary = left-shift by 1:
```
If   a = {a[2], a[1], a[0]}
Then a × 2 = {a[2], a[1], a[0], 1'b0}
```
Output `y` is just `a` with a zero appended at the LSB — pure wire routing.

### Multiply by 9

```verilog
// mult_8.v
module mult8 (input [2:0] a, output [5:0] y);
  assign y = a * 9;
endmodule
```

**Why zero gates?** `9 = 8 + 1`, so:
```
a × 9 = a × (8+1) = (a << 3) + a
      = {a[2],a[1],a[0], 0,0,0} + {0,0,0, a[2],a[1],a[0]}
      = {a[2],a[1],a[0], a[2],a[1],a[0]}
      = {a, a}  ← Just concatenate a with itself!
```

### Synthesis Results

<p align="center"><img src="images/flop_13.png" alt="mult8 — zero cells" width="100%"/></p>

> Both report **Number of cells: 0**. Yosys performs algebraic optimization *before* technology mapping — recognizing these as pure wire routing.

---

## Key Takeaways

1. **Simulation ≠ Synthesis.** Code can simulate but fail synthesis with non-synthesizable constructs.
2. **Coding style → silicon cell.** Async reset → `dfrtp` (dedicated pin). Sync reset → `dfxtp` + MUX at D.
3. **Zero-cost arithmetic.** Powers-of-2 multiplication = wiring only. `a×9 = {a,a}`. No gates.
4. **Hierarchical vs Flat.** Hierarchy aids debug and IP reuse; flattening enables cross-module optimization.
5. **CMOS prefers NAND.** OR is implemented as `NAND(INV, INV)` to avoid slow stacked PMOS.
6. **`.lib` drives everything.** Fast cells for setup, slow cells for hold — the library provides both.
7. **`abc` is crucial.** Boolean optimization via the ABC engine drastically reduces gate count before mapping.

---

## Acknowledgements

- **[Kunal Ghosh](https://github.com/kunalg123)** — Co-founder, VSD Corp. Pvt. Ltd.
- **[VSD Squadron](https://www.vlsisystemdesign.com/)** — Workshop platform & lab environment
- **[SkyWater PDK](https://github.com/google/skywater-pdk)** — Open-source 130nm PDK
- **[Yosys](https://github.com/YosysHQ/yosys)** — Open-source RTL synthesis
- **[Icarus Verilog](http://iverilog.icarus.com/)** — Open-source simulator
- **[GTKWave](http://gtkwave.sourceforge.net/)** — Open-source waveform viewer

---

<p align="center">
  <i>VSD Squadron Internship — 12-Hour Lab Assessment</i><br>
  <b>⭐ Star this repo if you found it helpful!</b>
</p>
