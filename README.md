# Computer Organization and Architecture Simulations

> 8 progressively complex digital circuit simulations — from a 2-bit logic unit to a 5-stage pipelined processor datapath — all implemented in Logisim.

---

## Table of Contents

- [Overview](#overview)
- [The 16-bit ISA](#the-16-bit-isa)
- [Repository Structure](#repository-structure)
- [Experiments](#experiments)
  - [Exp-01: 2-bit Logic Unit](#exp-01-2-bit-logic-unit)
  - [Exp-02: 2-bit Arithmetic Unit](#exp-02-2-bit-arithmetic-unit)
  - [Exp-03: 4-bit Universal Shift Register](#exp-03-4-bit-universal-shift-register)
  - [Exp-04: 4-bit Up-Down Counter](#exp-04-4-bit-up-down-counter)
  - [Exp-05: Register File](#exp-05-register-file)
  - [Exp-06: ALU Design](#exp-06-alu-design)
  - [Exp-07: Single-Cycle Datapath](#exp-07-single-cycle-datapath)
  - [Exp-08: Pipelined Datapath](#exp-08-pipelined-datapath)
- [How to Open the Files](#how-to-open-the-files)
- [License](#license)

---

## Overview

This repository collects 8 Computer Organization and Architecture simulations, arranged in a deliberate learning arc:

- **Exp-01 – 02** build the fundamental building blocks of an ALU (logic and arithmetic units)
- **Exp-03 – 04** introduce sequential circuits (shift registers and counters)
- **Exp-05 – 06** assemble those building blocks into a register file and a full ALU
- **Exp-07 – 08** compose everything into a working processor — first single-cycle, then pipelined

Every experiment was implemented in **Logisim**, a digital logic simulator. Experiments 01–04 were additionally prototyped on physical trainer boards using 74-series TTL ICs before being implemented in software.

---

## The 16-bit ISA

Experiments 05 through 08 all target a shared custom 16-bit Instruction Set Architecture. Understanding this ISA is essential for reading the datapath designs.

| Format | op | Field 2 | Field 3 | Field 4 |
|--------|----|---------|---------|---------|
| **R-type** | 4-bit opcode | rs (4-bit source) | rt (4-bit source) | rd (4-bit destination) |
| **I-type** | 4-bit opcode | rs (4-bit base) | rt (4-bit target) | immediate (4-bit offset) |
| **J-type** | 4-bit opcode | target address (12-bit) | — | — |

- **R-type** is used for register-to-register operations (ADD, SUB, AND, OR)
- **I-type** is used for memory access (load/store) using a base register + 4-bit immediate offset, sign-extended to 16 bits
- **J-type** is used for jumps

---

## Repository Structure

```
computer-architecture-simulations/
│
├── simulations/
│   ├── exp01-logic-unit/
│   │   ├── LS1.circ          # Logisim circuit file
│   │   └── ls1.jpg           # Screenshot of implementation
│   │
│   ├── exp02-arithmetic-unit/
│   │   ├── LS2.circ
│   │   └── ls2.jpg
│   │
│   ├── exp03-shift-register/
│   │   └── LS3.circ
│   │
│   ├── exp04-updown-counter/
│   │   ├── LS4.circ
│   │   └── ls4.jpg
│   │
│   ├── exp05-register-file/
│   │   └── LS5.circ
│   │
│   ├── exp06-alu/
│   │   └── LP6.circ
│   │
│   ├── exp07-single-cycle-datapath/
│   │   └── LS7.circ
│   │
│   └── exp08-pipelined-datapath/
│       ├── LP5.circ          # Initial implementation
│       └── LP5_2.circ        # Improved version (pipeline hazard fixed)
│
├── README.md
├── LICENSE
└── .gitignore
```

---

## Experiments

### Exp-01: 2-bit Logic Unit

**File:** `simulations/exp01-logic-unit/LS1.circ`

![Logic Unit Screenshot](simulations/exp01-logic-unit/ls1.jpg)

#### What it does
A 2-bit logic unit that performs four bitwise operations on two 2-bit inputs A and B. The active operation is selected by a 2-bit control input (S1, S0).

| S1 | S0 | Operation | Output |
|----|----|-----------|--------|
| 0  | 0  | AND       | A AND B |
| 0  | 1  | OR        | A OR B |
| 1  | 0  | XOR       | A XOR B |
| 1  | 1  | NOT       | NOT A |

#### How it works
Two 4×1 multiplexers (one per bit) select between the four pre-computed operation results. Each MUX receives AND, OR, XOR, and NOT as its four inputs and uses S1/S0 to route the correct result to the output.

This circuit is one half of a complete ALU — the logic half. It pairs with the arithmetic unit from Exp-02.

---

### Exp-02: 2-bit Arithmetic Unit

**File:** `simulations/exp02-arithmetic-unit/LS2.circ`

![Arithmetic Unit Screenshot](simulations/exp02-arithmetic-unit/ls2.jpg)

#### What it does
A 2-bit arithmetic unit that performs seven arithmetic micro-operations on two 2-bit inputs A and B, selected by S1, S0, and carry-in (Cin).

| S1 | S0 | Cin | Operation |
|----|----|-----|-----------|
| 0  | 0  | 0   | Add (A + B) |
| 0  | 0  | 1   | Add with Carry (A + B + 1) |
| 0  | 1  | 0   | Subtract with Borrow (A − B − 1) |
| 0  | 1  | 1   | Subtract (A − B) |
| 1  | 0  | 0   | Transfer A |
| 1  | 0  | 1   | Increment A (A + 1) |
| 1  | 1  | 0   | Decrement A (A − 1) |
| 1  | 1  | 1   | Transfer A |

#### How it works
Two 4×1 MUXes condition the B input (passing B, NOT B, 0, or 1) before feeding it into a pair of cascaded 1-bit full adders. The carry-in line is shared as both an arithmetic carry and as the operand for increment/decrement operations. Outputs are D1 D0 (result) and Cout (carry out).

---

### Exp-03: 4-bit Universal Shift Register

**File:** `simulations/exp03-shift-register/LS3.circ`

#### What it does
A 4-bit register capable of four distinct operations, selected by mode control bits S1 and S0.

| S1 | S0 | Operation |
|----|----|-----------|
| 0  | 0  | No change (hold current value) |
| 0  | 1  | Shift right (MSB ← serial-in-right) |
| 1  | 0  | Shift left (LSB ← serial-in-left) |
| 1  | 1  | Parallel load (load all 4 bits at once) |

#### How it works
Four D flip-flops each preceded by a 4×1 MUX. The MUX for each flip-flop has four inputs: the current Q output of that flip-flop (no-change), the Q output of the adjacent flip-flop (shift), the parallel data input (load), and the serial input. S1/S0 are shared across all four MUXes to select the mode simultaneously. A synchronous clear resets all flip-flops to 0.

---

### Exp-04: 4-bit Up-Down Counter

**File:** `simulations/exp04-updown-counter/LS4.circ`

![Up-Down Counter Screenshot](simulations/exp04-updown-counter/ls4.jpg)

#### What it does
A synchronous 4-bit binary counter that counts from 0 to 15 (up) or 15 to 0 (down) based on a control input. All flip-flops share a common clock, and a RESET signal clears the count to 0.

| UP | DOWN | Behaviour |
|----|------|-----------|
| 1  | 0    | Count up: 0 → 1 → 2 → … → 15 → 0 |
| 0  | 1    | Count down: 15 → 14 → … → 0 → 15 |

#### How it works
Built from four T flip-flops, each constructed from a D flip-flop and an XOR gate (T input XORed with Q feeds back to D). For counting up, the T input of each stage is the AND of all lower Q outputs. For counting down, the T input uses the complemented Q' outputs instead. A 2-input MUX at each stage selects between Q (count up) and Q' (count down) to propagate the enable signal.

---

### Exp-05: Register File

**File:** `simulations/exp05-register-file/LS5.circ`

#### What it does
A 16-bit register file — the general-purpose storage component inside the CPU datapath. It supports two simultaneous reads and one write per clock cycle.

| Port | Direction | Width | Purpose |
|------|-----------|-------|---------|
| Read Register 1 | Input | 4-bit | Selects which register to output on Read Data 1 |
| Read Register 2 | Input | 4-bit | Selects which register to output on Read Data 2 |
| Write Register  | Input | 4-bit | Selects which register to write |
| Write Data      | Input | 16-bit | Data to write |
| RegWrite        | Input | 1-bit | Write enable (must be 1 to write) |
| Read Data 1     | Output | 16-bit | Contents of Read Register 1 |
| Read Data 2     | Output | 16-bit | Contents of Read Register 2 |

#### How it works
16 registers, each 16 bits wide, implemented using Logisim's built-in register components. Two multiplexers (one per read port), each with 16 inputs, route the selected register's output to Read Data 1 and Read Data 2. A 4-to-16 decoder drives the write-enable lines of each register, gated by the RegWrite control signal.

The dual read ports allow the ALU to fetch both source operands (rs and rt from R-type instructions) in a single cycle, which is required by the single-cycle and pipelined datapaths in Exp-07 and Exp-08.

---

### Exp-06: ALU Design

**File:** `simulations/exp06-alu/LP6.circ`

#### What it does
A 16-bit Arithmetic Logic Unit that performs four operations and produces three status flags.

| ALUop | Operation |
|-------|-----------|
| 00    | AND |
| 01    | OR |
| 10    | ADD |
| 11    | SUB (via two's complement: invert B, set Cin = 1) |

**Outputs:**
- **Result** — 16-bit output
- **Zero** — 1 if Result == 0 (used for branch-equal comparisons)
- **Overflow** — 1 if signed overflow occurred (Cout of bit 15 ≠ Cout of bit 14)
- **CarryOut** — unsigned carry out of bit 15

#### How it works
Built as a hierarchy of subcircuits:

1. **1-bit ALU subcircuit** — takes inputs A, B, CarryIn; computes AND, OR, and full-add; a 2-input MUX on B handles inversion for SUB; a 3-input MUX on ALUop selects the result.
2. **16-bit ALU** — 16 copies of the 1-bit ALU chained carry-out to carry-in (ripple carry). The MSB's CarryIn feeds the Cin input (set to 1 for SUB).
3. **Zero flag** — a 16-input NOR gate on all result bits.
4. **Overflow flag** — XOR of CarryOut from bit 15 and CarryOut from bit 14.

---

### Exp-07: Single-Cycle Datapath

**File:** `simulations/exp07-single-cycle-datapath/LS7.circ`

#### What it does
A complete single-cycle processor datapath for the 16-bit ISA. Every instruction — fetch, decode, execute, memory access, write-back — completes in exactly one clock cycle. No datapath component is shared across stages.

#### Datapath components and their connections

```
PC ──► Instruction Memory ──► [IF/ID boundary]
                │
                ▼
         Register File (rs, rt → Read Data 1, Read Data 2)
                │                        │
                │                   Sign Extender
                │                   (4-bit imm → 16-bit)
                ▼                        │
              ALU ◄─────── MUX ◄─────────┘
          (RD1, RD2 or sign-ext)
                │
          ┌─────┴──────┐
          │            ▼
          │       Data Memory
          │       (addr=ALU result)
          ▼            │
      MUX ◄────────────┘
          │
          ▼
     Register File Write Data (rd)
```

**Key design decisions:**
- The PC increments by 1 each cycle (16-bit word-addressed)
- A MUX between the register file and ALU selects between rt (R-type) and the sign-extended immediate (I-type load/store)
- RegWrite, MemRead, MemWrite, and ALUSrc control signals are set externally (no control unit implemented — this is a datapath-only design)

---

### Exp-08: Pipelined Datapath

**Files:**
- `simulations/exp08-pipelined-datapath/LP5.circ` — initial implementation
- `simulations/exp08-pipelined-datapath/LP5_2.circ` — corrected implementation *(use this one)*

#### What it does
The single-cycle datapath from Exp-07 extended to a 5-stage pipeline. Multiple instructions execute simultaneously, each in a different stage.

| Stage | Name | What happens |
|-------|------|--------------|
| IF  | Instruction Fetch   | PC → Instruction Memory → fetch instruction |
| ID  | Instruction Decode  | Instruction → Register File reads (rs, rt) + sign extend |
| EX  | Execute             | ALU computes result or memory address |
| MEM | Memory Access       | Data Memory read (lw) or write (sw) |
| WB  | Write Back          | Result written back to Register File |

#### Pipeline registers
Four registers separate the five stages, latching all signals that must be passed forward:

| Register | Separates | Approximate width |
|----------|-----------|-------------------|
| IF/ID  | IF → ID | 16-bit instruction + 16-bit PC+1 |
| ID/EX  | ID → EX | 2× 16-bit read data + 4-bit rd + 4-bit immediate |
| EX/MEM | EX → MEM | 16-bit ALU result + 16-bit write data + 1-bit zero |
| MEM/WB | MEM → WB | 16-bit read data + 16-bit ALU result |

#### The hazard fixed in LP5_2.circ
In the initial design (`LP5.circ`), the Write Register address for the WB stage is taken directly from the Instruction Memory output — which by the time WB runs, is already pointing at a *later* instruction's rd field. `LP5_2.circ` fixes this by threading the rd field through the ID/EX, EX/MEM, and MEM/WB pipeline registers so the correct destination register address arrives at WB alongside the data being written.

---

## How to Open the Files

1. Download **Logisim Evolution** from the [official releases page](https://github.com/logisim-evolution/logisim-evolution/releases) (v3.x recommended)
2. Launch Logisim Evolution
3. Go to **File → Open** and select any `.circ` file
4. For Exp-08, open **`LP5_2.circ`** — this is the corrected and complete version
5. Experiments that use subcircuits (Exp-06, 07, 08) will load all subcircuits automatically from within the same `.circ` file

> **Note:** These files were saved with the original Logisim 2.7.1. Logisim Evolution opens them too, in compatibility mode, after an "old file format" warning.

---

## License

MIT License — see [LICENSE](LICENSE). Free for educational reuse and adaptation.

## 👤 Author

GitHub: [asifulshiam](https://github.com/asifulshiam)
