<h1 align="center">VSD Squadron — RTL Design & Synthesis Lab Report</h1>

<p align="center">
  <b>Hands-on labs: RTL simulation, gate-level synthesis, timing libraries & flip-flop design<br>Open-source EDA tools on SkyWater 130nm PDK</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Module_1-RTL_Simulation_&_Synthesis-blueviolet?style=for-the-badge" alt="Module 1"/>
  <img src="https://img.shields.io/badge/Module_2-Timing_Libs_&_Flops-blueviolet?style=for-the-badge" alt="Module 2"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tools-Icarus_Verilog_%7C_GTKWave_%7C_Yosys-informational?style=flat-square&logo=verilog" alt="Tools"/>
  <img src="https://img.shields.io/badge/PDK-SkyWater_130nm-orange?style=flat-square" alt="PDK"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square" alt="Status"/>
</p>

---

## Overview

This repo captures a **12-hour hands-on assessment** from the **VSD Squadron Internship** — walking through the full ASIC front-end pipeline: Verilog RTL → Simulation → Waveforms → Gate-Level Synthesis.

| | |
|:---|:---|
| **Program** | VSD Squadron Internship — SoC Design & Synthesis |
| **Duration** | 12-hour lab (Module 1 + Module 2) |
| **Tools** | Icarus Verilog · GTKWave · Yosys 0.7 |
| **PDK** | SkyWater SKY130 (`sky130_fd_sc_hd__tt_025C_1v80.lib`) |
| **Platform** | Ubuntu VM (VirtualBox) |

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

---

## Design File Index

| File | Module | Type | Function |
|:---|:---|:---|:---|
| `good_mux.v` | `good_mux` | Combinational | 2:1 MUX — selects `i0`/`i1` via `sel` |
| `multiple_modules.v` | `multiple_modules` | Hierarchical | AND + OR sub-modules |
| `dff_asyncres.v` | `dff_asyncres` | Sequential | DFF with async reset |
| `dff_async_set.v` | `dff_async_set` | Sequential | DFF with async set |
| `dff_syncres.v` | `dff_syncres` | Sequential | DFF with sync reset |
| `mult_2.v` / `mult_8.v` | `mul2` / `mult8` | Combinational | ×2 / ×8 — zero gate optimization |

---

## Module 1 — RTL Simulation & Synthesis

### 1.1 File Exploration

```bash
cd /home/vsd/VLSI/sky130RTLDesignAndSynthesisWorkshop/verilog_files && ls
```

<p align="center">
  <img src="images/part_11.png" alt="File listing" width="100%"/>
</p>

---

### 1.2 Simulating a 2:1 MUX

```mermaid
flowchart LR
    A["good_mux.v\n+ tb_good_mux.v"] -->|iverilog| B["a.out"]
    B -->|"./a.out"| C["tb_good_mux.vcd"]
    C -->|gtkwave| D["Waveform Viewer"]
    style A fill:#8E44AD,stroke:#6C3483,color:#fff
    style B fill:#2980B9,stroke:#1F618D,color:#fff
    style C fill:#F39C12,stroke:#D68910,color:#fff
    style D fill:#27AE60,stroke:#1E8449,color:#fff
```

```bash
iverilog good_mux.v tb_good_mux.v
./a.out
```

<p align="center">
  <img src="images/part21.png" alt="Simulation output" width="100%"/>
</p>

---

### 1.3 Waveform Analysis

```bash
gtkwave tb_good_mux.vcd
```

<p align="center">
  <img src="images/part22.png" alt="GTKWave signal tree" width="100%"/>
</p>

<p align="center">
  <img src="images/part23.png" alt="MUX waveform" width="100%"/>
</p>

> **Result:** When `sel=0` → `y` follows `i0`. When `sel=1` → `y` follows `i1`. ✅ Correct MUX behavior.

---

### 1.4 RTL & Testbench Source

```bash
gvim tb_good_mux.v -o good_mux.v
```

<p align="center">
  <img src="images/part32.png" alt="Source code in gvim" width="100%"/>
</p>

<details>
<summary><b>📄 good_mux.v</b></summary>

```verilog
module good_mux (input i0, input i1, input sel, output reg y);
  always @ (*)
  begin
    if (sel) y <= i1;
    else     y <= i0;
  end
endmodule
```
</details>

<details>
<summary><b>📄 tb_good_mux.v</b></summary>

```verilog
`timescale 1ns / 1ps
module tb_good_mux;
  reg i0, i1, sel; wire y;
  good_mux uut (.sel(sel), .i0(i0), .i1(i1), .y(y));
  initial begin
    $dumpfile("tb_good_mux.vcd");
    $dumpvars(0, tb_good_mux);
    sel = 0; i0 = 0; i1 = 0;
  end
endmodule
```
</details>

---

### 1.5 Yosys — Loading the Library

```mermaid
flowchart LR
    A["Launch Yosys"] --> B["read_liberty\n(sky130 .lib)"]
    B --> C["428 cell types\nloaded"]
    style A fill:#E74C3C,stroke:#CB4335,color:#fff
    style B fill:#F39C12,stroke:#D68910,color:#fff
    style C fill:#27AE60,stroke:#1E8449,color:#fff
```

```bash
yosys
yosys> read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center">
  <img src="images/part71.png" alt="Yosys launch" width="100%"/>
</p>

<p align="center">
  <img src="images/part72.png" alt="Liberty file loaded" width="100%"/>
</p>

---

### 1.6 Running Synthesis

```bash
yosys> read_verilog good_mux.v
yosys> synth -top good_mux
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center">
  <img src="images/part73.png" alt="Read verilog" width="100%"/>
</p>

<p align="center">
  <img src="images/part74.png" alt="Synth command" width="60%"/>
</p>

<p align="center">
  <img src="images/part75.png" alt="Synthesis stats" width="50%"/>
</p>

> Yosys infers **1 MUX primitive** (`$_MUX_`), then maps it to SKY130 cells via ABC.

---

### 1.7 Synthesized Schematic

```bash
yosys> show
```

<p align="center">
  <img src="images/part76.png" alt="Netlist schematic" width="100%"/>
</p>

> Implemented with 3 cells: `clkinv_1` + `nand2_1` + `o21ai_0` → realizes `y = (sel·i1) + (sel'·i0)`.

---

### 1.8 Gate-Level Netlist

```bash
yosys> write_verilog good_mux_netlist.v
```

<p align="center">
  <img src="images/part91.png" alt="Write netlist" width="60%"/>
</p>

<p align="center">
  <img src="images/part92.png" alt="Netlist source" width="100%"/>
</p>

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

## Module 2 — Timing Libraries, Hierarchical Synthesis & Flop Styles

```mermaid
flowchart LR
    A["📚 .lib Exploration"] --> B["🏗️ Hierarchical vs Flat\nSynthesis"]
    B --> C["🔄 Flop Styles\n(Async/Sync)"]
    C --> D["⚡ Special Case\nOptimization"]
    style A fill:#1ABC9C,stroke:#148F77,color:#fff
    style B fill:#E67E22,stroke:#CA6F1E,color:#fff
    style C fill:#8E44AD,stroke:#6C3483,color:#fff
    style D fill:#E74C3C,stroke:#CB4335,color:#fff
```

---

### 2.1 Exploring the Liberty File

```bash
gvim ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

<p align="center">
  <img src="images/lib_1.png" alt="Opening .lib" width="100%"/>
</p>

<p align="center">
  <img src="images/lib_2.png" alt="Library header" width="100%"/>
</p>

> **Library:** `sky130_fd_sc_hd` | **Corner:** TT (Typical), 25°C, 1.80V | **Delay model:** NLDM (table lookup)

---

### 2.2 Cell Definitions & Behavioral Models

<p align="center">
  <img src="images/lib_4.png" alt="Cell definition a2111o" width="100%"/>
</p>

> Each cell has a boolean function + leakage power per input state. Example: `a2111o` → `X = ((A1 & A2) | B1 | C1 | D1)`

---

### 2.3 Timing Arcs & Delay Tables

<p align="center">
  <img src="images/lib_5.png" alt="NLDM tables" width="100%"/>
</p>

> 2D lookup tables for `cell_rise`/`cell_fall`/`rise_transition`/`fall_transition` indexed by input slew × output capacitance.

---

### 2.4 Comparing Cell Flavors

<p align="center">
  <img src="images/lib_6.png" alt="and2_0 vs and2_2 vs and2_4" width="100%"/>
</p>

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

> `and2_0` (6.256 area) → smallest/slowest. `and2_4` (8.758 area) → largest/fastest.

---

### 2.5 Hierarchical Synthesis

```bash
yosys> read_verilog multiple_modules.v
yosys> synth -top multiple_modules
```

<p align="center">
  <img src="images/hier_1.png" alt="Reading multiple_modules" width="100%"/>
</p>

<p align="center">
  <img src="images/hier_3.png" alt="Hierarchical stats" width="100%"/>
</p>

> `sub_module1` → 1 `$_AND_`, `sub_module2` → 1 `$_OR_`, top → 2 cells total.

---

### 2.6 Hierarchical Schematic

```bash
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show multiple_modules
```

<p align="center">
  <img src="images/hier_5.png" alt="Hierarchical schematic" width="100%"/>
</p>

> Module boundaries preserved — `u1` and `u2` are distinct blocks connected by `net1`.

---

### 2.7 Flat Synthesis & Comparison

After `flatten`, all hierarchy dissolves:

```mermaid
flowchart LR
    subgraph Hierarchical
        S1["sub_module1\n(AND)"] --> N["net1"] --> S2["sub_module2\n(OR)"]
    end
    subgraph Flat
        I1["a"] --> G1["AND"] --> G2["OR gate as\nNAND+INV"] --> O["y"]
        I2["b"] --> G1
        I3["c"] --> G2
    end
    style S1 fill:#3498DB,stroke:#2471A3,color:#fff
    style S2 fill:#3498DB,stroke:#2471A3,color:#fff
    style G1 fill:#E74C3C,stroke:#CB4335,color:#fff
    style G2 fill:#E74C3C,stroke:#CB4335,color:#fff
```

<p align="center">
  <img src="images/hier_8.png" alt="Flat schematic" width="100%"/>
</p>

| Aspect | Hierarchical | Flat |
|:---|:---|:---|
| Module boundaries | Preserved | Dissolved |
| Optimization | Per-module | Cross-module |
| Best for | IP reuse, debug | Final area/timing push |

> In flat mode, the OR gate becomes `NAND(INV, INV)` — CMOS avoids stacked PMOS (NOR is slow).

---

### 2.8 Sub-Module Synthesis

<p align="center">
  <img src="images/hier_7.png" alt="Sub-module synthesis" width="70%"/>
</p>

> Useful for large designs — synthesize a sub-module once, reuse the netlist everywhere it's instantiated.

---

### 2.9 Flip-Flop Coding Styles

Three DFF variants are explored:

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

```mermaid
flowchart LR
    A["Async Reset DFF"] --- B["Reset immediately\non assertion"]
    C["Async Set DFF"] --- D["Set to 1 immediately\non assertion"]
    E["Sync Reset DFF"] --- F["Reset only on\nnext clock edge"]
    style A fill:#E74C3C,stroke:#CB4335,color:#fff
    style C fill:#F39C12,stroke:#D68910,color:#fff
    style E fill:#3498DB,stroke:#2471A3,color:#fff
```

<details>
<summary><b>📄 dff_asyncres.v</b></summary>

```verilog
module dff_asyncres (input clk, input async_reset, input d, output reg q);
  always @ (posedge clk, posedge async_reset)
  begin
    if (async_reset) q <= 1'b0;
    else             q <= d;
  end
endmodule
```
</details>

<details>
<summary><b>📄 dff_async_set.v</b></summary>

```verilog
module dff_async_set (input clk, input async_set, input d, output reg q);
  always @ (posedge clk, posedge async_set)
  begin
    if (async_set) q <= 1'b1;
    else           q <= d;
  end
endmodule
```
</details>

<details>
<summary><b>📄 dff_syncres.v</b></summary>

```verilog
module dff_syncres (input clk, input sync_reset, input d, output reg q);
  always @ (posedge clk)
  begin
    if (sync_reset) q <= 1'b0;
    else            q <= d;
  end
endmodule
```
</details>

---

### 2.10 Async Reset DFF — Simulation

```bash
iverilog dff_asyncres.v tb_dff_asyncres.v && ./a.out
gtkwave tb_dff_asyncres.vcd
```

<p align="center">
  <img src="images/flop_5.png" alt="Async reset waveform" width="100%"/>
</p>

> `async_reset` HIGH → `q` drops to 0 **instantly**, no clock needed. ✅

---

### 2.11 Sync Reset DFF — Simulation

```bash
iverilog dff_syncres.v tb_dff_syncres.v && ./a.out
gtkwave tb_dff_syncres.vcd
```

<p align="center">
  <img src="images/flop_6.png" alt="Sync reset waveform" width="100%"/>
</p>

> `sync_reset` HIGH → `q` resets only at the **next rising clock edge**. ✅

---

### 2.12 Async Reset DFF — Synthesis

```mermaid
flowchart LR
    A["dff_asyncres.v"] -->|Yosys| B["$_DFF_PP0_"]
    B -->|dfflibmap| C["sky130_fd_sc_hd__dfrtp_1\n(DFF + active-low RESET_B)"]
    D["Inverter added:\nactive-high → active-low"]
    style A fill:#8E44AD,stroke:#6C3483,color:#fff
    style B fill:#F39C12,stroke:#D68910,color:#fff
    style C fill:#27AE60,stroke:#1E8449,color:#fff
    style D fill:#E74C3C,stroke:#CB4335,color:#fff
```

```bash
yosys> read_verilog dff_asyncres.v
yosys> synth -top dff_asyncres
yosys> dfflibmap -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> show
```

<p align="center">
  <img src="images/flop_7.png" alt="Synth dff_asyncres" width="80%"/>
</p>

<p align="center">
  <img src="images/flop_8.png" alt="Stats — DFF_PP0" width="80%"/>
</p>

<p align="center">
  <img src="images/flop_9.png" alt="Schematic — dfrtp_1" width="100%"/>
</p>

> Maps to `dfrtp_1` with an auto-inserted inverter to bridge active-high reset → active-low `RESET_B`.

---

### 2.13 Async Set DFF — Synthesis

<p align="center">
  <img src="images/flop_10.png" alt="Schematic — dfstp_2" width="100%"/>
</p>

> Maps to **`sky130_fd_sc_hd__dfstp_2`** (DFF with active-low set). Inverter bridges active-high → `SET_B`.

---

### 2.14 Multiplier Optimization

Yosys recognizes power-of-2 multiplications as bit shifts — **zero gates needed**:

```mermaid
flowchart LR
    A["a × 2"] -->|"= {a, 1'b0}"| B["Left-shift by 1\n0 gates, 0 area"]
    C["a × 8"] -->|"= {a, 3'b000}"| D["Left-shift by 3\n0 gates, 0 area"]
    style A fill:#3498DB,stroke:#2471A3,color:#fff
    style B fill:#27AE60,stroke:#1E8449,color:#fff
    style C fill:#3498DB,stroke:#2471A3,color:#fff
    style D fill:#27AE60,stroke:#1E8449,color:#fff
```

<p align="center">
  <img src="images/flop_13.png" alt="mult8 — zero cells" width="100%"/>
</p>

> ABC reports: *"Extracted 0 gates and 0 wires"* — pure wire routing, no hardware needed.

---

## Key Takeaways

1. **Simulation ≠ Synthesis.** Code can simulate but fail synthesis with non-synthesizable constructs.
2. **Coding style → silicon cell.** Async reset → `dfrtp` (dedicated pin). Sync reset → `dfxtp` + MUX at D.
3. **Zero-cost arithmetic.** Powers-of-2 multiplication = wiring only. No gates.
4. **Hierarchical vs Flat.** Hierarchy aids debug; flattening enables cross-module optimization.
5. **CMOS prefers NAND.** OR is implemented as `NAND(INV, INV)` to avoid slow stacked PMOS.
6. **`.lib` drives everything.** Fast cells for setup, slow cells for hold — the library provides both.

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
