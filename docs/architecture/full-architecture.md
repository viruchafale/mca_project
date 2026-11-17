# Complete Single-Cycle RV32I Processor Architecture

This document presents the complete ten-instruction single-cycle RV32I processor architecture implemented in [`rtl/rv32i_cpu.v`](../../rtl/rv32i_cpu.v), integrating fetch, decode, register file, immediate generation, ALU execution, branching, data memory, writeback multiplexing, and defensive fault gating.

![Complete Single-Cycle RV32I Architecture](rv32i_full_architecture.png)

*High-resolution vector version: [`rv32i_full_architecture.svg`](rv32i_full_architecture.svg)*

---

## Interactive Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    PC["<b>Program Counter</b><br/>u_pc (rtl/pc.v)<br/>Sync reset -> RESET_PC<br/>enable = advance"]
    IMEM["<b>Instruction Memory (ROM)</b><br/>u_imem (rtl/instruction_memory.v)<br/>256 x 32-bit async read<br/>pc[9:2], checks alignment & < 1 KiB"]
    CTRL["<b>Control Unit & Decoder</b><br/>u_control (rtl/control_unit.v)<br/>opcode[6:0], funct3[14:12], funct7[31:25]"]
    RF["<b>Register File</b><br/>u_register_file (rtl/register_file.v)<br/>32 x 32-bit, x0 hardwired 0<br/>2 async reads, 1 sync write"]
    IMM["<b>Immediate Generator</b><br/>u_immediate (rtl/immediate_generator.v)<br/>I / S / B sign-extension"]
    ALUMUX{{"<b>ALU Operand-2 MUX</b><br/>alu_src_immediate"}}
    ALU["<b>ALU</b><br/>u_alu (rtl/alu.v)<br/>ADD, SUB, AND, OR, XOR<br/>+ LW/SW effective address"]
    BR["<b>Branch & Next-PC Unit</b><br/>u_branch (rtl/branch_unit.v)<br/>BEQ / BNE compare<br/>target = pc + immediate<br/>next_pc = taken ? target : pc + 4"]
    DMEM["<b>Data Memory (RAM)</b><br/>u_dmem (rtl/data_memory.v)<br/>256 x 32-bit, async LW read<br/>sync SW write, preserved on reset"]
    WBMUX{{"<b>Writeback MUX</b><br/>u_writeback (rtl/writeback_mux.v)<br/>select_memory"}}
    FAULT["<b>Defensive Fault Gating & Latch</b><br/>rtl/rv32i_cpu.v<br/>advance, debug_execute,<br/>fault, fault_cause[1:0]"]

    PC -->|"debug_pc [31:0]"| IMEM
    PC -->|"debug_pc [31:0]"| BR
    BR -->|"debug_next_pc [31:0]"| PC

    IMEM -->|"inst [31:0]"| CTRL
    IMEM -->|"rs1 [19:15], rs2 [24:20], rd [11:7]"| RF
    IMEM -->|"inst [31:0]"| IMM

    CTRL -.->|"imm_select [1:0]"| IMM
    CTRL -.->|"alu_src_immediate"| ALUMUX
    CTRL -.->|"alu_operation [2:0]"| ALU
    CTRL -.->|"branch_mode [1:0]"| BR
    CTRL -.->|"select_memory"| WBMUX

    RF -->|"operand1 [31:0]"| ALU
    RF -->|"operand1 [31:0]"| BR
    RF -->|"operand2 [31:0]"| ALUMUX
    RF -->|"operand2 [31:0]"| BR
    RF -->|"operand2 -> write_data (SW)"| DMEM
    IMM -->|"immediate [31:0]"| ALUMUX
    IMM -->|"immediate [31:0]"| BR

    ALUMUX -->|"alu_operand2 [31:0]"| ALU
    ALU -->|"alu_result [31:0] (addr)"| DMEM
    ALU -->|"alu_result [31:0]"| WBMUX
    DMEM -->|"debug_mem_read_data [31:0]"| WBMUX
    WBMUX -->|"debug_write_data [31:0]"| RF

    IMEM -->|"fetch_valid"| FAULT
    CTRL -->|"instruction_valid, decoded_*"| FAULT
    BR -->|"debug_branch_taken, target_aligned"| FAULT
    DMEM -->|"data_valid"| FAULT

    FAULT -->|"advance (enable)"| PC
    FAULT -->|"debug_reg_write"| RF
    FAULT -->|"debug_mem_read, debug_mem_write"| DMEM
```

---

## RTL Module & Signal Summary (`rtl/rv32i_cpu.v`)

| Instance | RTL File | Role in Single Cycle | Clocking |
|---|---|---|---|
| `u_pc` | [`rtl/pc.v`](../../rtl/pc.v) | Holds `debug_pc`; resets to `RESET_PC` (`0`); updates on `advance` | Synchronous (`posedge clk`) |
| `u_imem` | [`rtl/instruction_memory.v`](../../rtl/instruction_memory.v) | 256×32 instruction ROM (`pc[9:2]`); flags `fetch_valid` | Combinational |
| `u_control` | [`rtl/control_unit.v`](../../rtl/control_unit.v) | Decodes `ADD, SUB, AND, OR, XOR, ADDI, LW, SW, BEQ, BNE` | Combinational |
| `u_register_file` | [`rtl/register_file.v`](../../rtl/register_file.v) | 32×32 registers (`x0 = 0`); async reads, sync write on `debug_reg_write` | Async Read / Sync Write |
| `u_immediate` | [`rtl/immediate_generator.v`](../../rtl/immediate_generator.v) | Sign-extends I (`00`), S (`01`), and B (`10`) immediates | Combinational |
| `u_alu` | [`rtl/alu.v`](../../rtl/alu.v) | Arithmetic/logic ops and `LW`/`SW` effective address (`rs1 + imm`) | Combinational |
| `u_branch` | [`rtl/branch_unit.v`](../../rtl/branch_unit.v) | `BEQ`/`BNE` compare, `target = pc + imm`, alignment check, `next_pc` mux | Combinational |
| `u_dmem` | [`rtl/data_memory.v`](../../rtl/data_memory.v) | 256×32 RAM (`addr[9:2]`); async `LW` read, sync `SW` write, reset-safe | Async Read / Sync Write |
| `u_writeback` | [`rtl/writeback_mux.v`](../../rtl/writeback_mux.v) | Selects `alu_result` vs `debug_mem_read_data` for register writeback | Combinational |
| Fault Logic | [`rtl/rv32i_cpu.v`](../../rtl/rv32i_cpu.v) | Suppresses side effects pre-edge and latches `fault_cause` (`01`/`10`/`11`) | Combinational Gate + Sync Latch |
