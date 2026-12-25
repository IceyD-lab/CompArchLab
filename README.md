# risc-iv-32-neumann-microcode — RTL schema

Lab 3 · Computer System Architecture (ITMO) · Фам Куанг Зыонг, P3231

Variant: **risc-iv-32-neumann-microcode**


## Blocks (DataPath)

| Block | Purpose |
|---|---|
| **PC** | address of the current instruction; updated through **MUX PC** (0: ALUOut — jump/branch target, 1: ALU result — PC+4 for `WB_ALU`, `WB_MEM`, `SW_MEM`, `SB_MEM`, `BR_SKIP`). A JALR target `A+Imm` is first written to ALUOut; there is no separate rs1 input to MUX PC. |
| **MUX ADDR** | one memory for code and data (von Neumann): address = ALUOut (0, data access) or PC (1, instruction fetch) |
| **Memory (RAM)** | 64 KiB, instructions + data; byte lane by `addr[1:0]` and `mem_byte`; signals `mem_rd`, `mem_wr`, `mem_byte`, `ram_cs` |
| **MMIO Address Compare** | hardwired MMIO: 0x80…0x83 (input) / 0x84…0x87 (output) → `io_cs`; otherwise `ram_cs` |
| **IO ports** | 0x80 input stream, 0x84 output stream; read/write qualified by `io_cs & mem_rd` / `io_cs & mem_wr` |
| **MUX MEM** | data from RAM (0) or IO (1), selected by `io_cs`; output goes to IR, Sign Ext 8→32 and MUX LD |
| **IR** | instruction register (32 bit); fields go to RF and Imm Gen; `IR.opcode[5:0] + funct4` goes to Mapping ROM / ALU Control; `IR.funct3[2:0]` goes to Branch Unit |
| **Sign Ext 8→32 / MUX LD / MDR** | loaded data: word (0) or sign-extended byte (1, `lb`); `MDR` is the loaded-data register |
| **Register File** | 32 × 32 bit, x0 = 0; 2 read ports (rs1, rs2), 1 write port (rd, WD from MUX WB) |
| **MUX WB** | write-back data: ALUOut (0), ALU result (1, `jal`: PC+4), MDR (2, loads) |
| **Sign Ext / Imm Gen** | extracts the immediate from IR by instruction format and sign-extends it |
| **A, B** | latched register operands |
| **MUX ALU A / MUX ALU B** | ALU operands: A / PC / 0 and B / Imm / 4 |
| **ALU + ALU Control** | `alu_op` = 0 → ADD, 1 → operation selected by `IR.opcode + funct4` |
| **ALUOut** | ALU result register; also data address for LOAD/STORE and jump/branch target |
| **Branch Unit** | compares A and B according to `IR.funct3[2:0]` → `br_taken` to the Sequencer |

## Control Unit (microprogrammed)

**µPC** addresses the **µROM** (21 words × 28 bit). Each microinstruction is one clock cycle. **MUX µPC** chooses the next µaddr: dispatch from the **Mapping ROM** (by opcode), the `µaddr` field (jump), or µPC+1. The **Sequencer** makes the choice from the `seq` field and `br_taken`: 0 next · 1 dispatch · 2 jump · 3 cond (br_taken ? µaddr : µPC+1).

Microinstruction fields: `pc_wr sel_pc sel_addr mem_rd mem_wr mem_byte ir_wr mdr_wr sel_ld rf_wr sel_wb(2) a_wr b_wr sel_alu_a(2) sel_alu_b(2) alu_op aluout_wr seq(2) µaddr(5) halt` = 28 bit.

## Microprogram


| µaddr | name | RTL | active control signals | seq |
|---|---|---|---|---|
| 0 | **FETCH** | IR ← mem[PC] | sel_addr=1 (PC), mem_rd, ir_wr | next |
| 1 | **DECODE** | A ← RF[rs1]; B ← RF[rs2]; ALUOut ← PC + Imm | a_wr, b_wr, sel_alu_a=1 (PC), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | dispatch |
| 2 | **R_EXEC** | ALUOut ← A op B | sel_alu_a=0 (A), sel_alu_b=0 (B), alu_op=1 (IR), aluout_wr | next |
| 3 | **WB_ALU** | RF[rd] ← ALUOut; PC ← PC + 4 | sel_wb=0 (ALUOut), rf_wr, sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_pc=1 (ALU), pc_wr | jump 0 |
| 4 | **I_EXEC** | ALUOut ← A op Imm | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=1 (IR), aluout_wr | jump 3 |
| 5 | **LUI_EXEC** | ALUOut ← 0 + Imm | sel_alu_a=2 (0), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | jump 3 |
| 6 | **LW_ADDR** | ALUOut ← A + Imm | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | next |
| 7 | **LW_MEM** | MDR ← mem[ALUOut] | sel_addr=0 (ALUOut), mem_rd, sel_ld=0 (word), mdr_wr | next |
| 8 | **WB_MEM** | RF[rd] ← MDR; PC ← PC + 4 | sel_wb=2 (MDR), rf_wr, sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_pc=1 (ALU), pc_wr | jump 0 |
| 9 | **LB_ADDR** | ALUOut ← A + Imm | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | next |
| 10 | **LB_MEM** | MDR ← sext(mem[ALUOut][7:0]) | sel_addr=0 (ALUOut), mem_rd, mem_byte, sel_ld=1 (byte), mdr_wr | jump 8 |
| 11 | **SW_ADDR** | ALUOut ← A + Imm | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | next |
| 12 | **SW_MEM** | mem[ALUOut] ← B; PC ← PC + 4 | sel_addr=0 (ALUOut), mem_wr, sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_pc=1 (ALU), pc_wr | jump 0 |
| 13 | **SB_ADDR** | ALUOut ← A + Imm | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | next |
| 14 | **SB_MEM** | mem[ALUOut] ← B[7:0]; PC ← PC + 4 | sel_addr=0 (ALUOut), mem_wr, mem_byte, sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_pc=1 (ALU), pc_wr | jump 0 |
| 15 | **JUMP** | PC ← ALUOut | sel_pc=0 (ALUOut), pc_wr | jump 0 |
| 16 | **JAL** | RF[rd] ← PC + 4; PC ← ALUOut | sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_wb=1 (ALU), rf_wr, sel_pc=0 (ALUOut), pc_wr | jump 0 |
| 17 | **JALR_ADDR** | ALUOut ← A + Imm (target) | sel_alu_a=0 (A), sel_alu_b=1 (Imm), alu_op=0, aluout_wr | jump 16 |
| 18 | **BRANCH** | if cond(A, B): goto JUMP | no datapath signals; Branch Unit compares A and B by `IR.funct3[2:0]` | cond 15 |
| 19 | **BR_SKIP** | PC ← PC + 4 | sel_alu_a=1 (PC), sel_alu_b=2 (4), alu_op=0, sel_pc=1 (ALU), pc_wr | jump 0 |
| 20 | **HALT** | stop | halt | — |

## Mapping ROM

`Mapping ROM` receives `IR.opcode[5:0]`, plus `funct4` for LOAD/STORE (`lw`/`lb` and `sw`/`sb` share a primary opcode and differ only by funct4). Branch conditions share opcode 0x05 and are distinguished inside Branch Unit by `IR.funct3[2:0]`.

| opcode | funct | µaddr | microprogram | cycles (incl. FETCH + DECODE) |
|---|---:|---:|---|---|
| add, sub, mul, mulh, div, rem, sll, srl, sra, and, or, xor | 0…11 | 2 | R_EXEC | 4 |
| addi, slti, andi, ori, xori, slli, srli, srai, mv (= addi rd, rs, 0) | 0…7 | 4 | I_EXEC | 4 |
| lui | — | 5 | LUI_EXEC | 4 |
| lw | 0 | 6 | LW_ADDR | 5 |
| lb | 1 | 9 | LB_ADDR | 5 |
| sw | 0 | 11 | SW_ADDR | 4 |
| sb | 1 | 13 | SB_ADDR | 4 |
| j | — | 15 | JUMP | 3 |
| jal | — | 16 | JAL | 3 |
| jalr (I-format, then shares JAL) | — | 17 | JALR_ADDR | 4 |
| beq, bne, blt, bge, bltu, bgeu, beqz, bnez (rs2 = zero) | 0…7 (funct3) | 18 | BRANCH | 4 (taken or not) |
| halt | — | 20 | HALT | 3 |

## Notes

- Instruction formats are RISC-V-like (R, I, S, B, U, J); `mv rd, rs` = `addi rd, rs, 0`, `jalr rd, rs1, k` = I-format (two micro-steps: JALR_ADDR then JAL), `beqz`/`bnez` compare with `zero`.
- DECODE always computes `ALUOut ← PC + Imm`; it is used only by `j`, `jal` and branches (target = address of the jump instruction + offset, as in Wrench; offsets are not scaled). JALR overwrites ALUOut in JALR_ADDR.
- Conditional branch = conditional **microbranch**: no gating of `pc_wr` is needed. `BRANCH` selects `JUMP` when `br_taken=1`, otherwise `BR_SKIP`.
- NOP = `addi zero, zero, 0`: FETCH → DECODE → I_EXEC → WB_ALU (write to x0 ignored).
- `j` has its own opcode 0x09 so Mapping ROM selects JUMP (15), not JAL (16); `jal` is 0x07. `jal x0, ...` does not write a link because writes to x0 are ignored.
- IO: the MMIO compare drives `io_cs`; `io_cs` selects IO data on MUX MEM and qualifies `mem_rd`/`mem_wr`. `mem_rd`, `mem_wr`, `mem_byte` are global µIR fields (see the DataPath legend). `B` is the store-data bus for RAM and IO.
- Byte access: `lb`/`sb` use `addr[1:0]` and `mem_byte`; little-endian. For `lw`/`sw`, `addr[1:0]=00`. `LB_MEM` uses `sel_ld=1`; RAM/IO return the selected byte in the low 8 bits and Sign Ext 8→32 extends it.
- No cache, no pipeline, no interrupts/exceptions, no hardware flags or stack; no separate MAR or PC+4 adder — their roles are taken by ALUOut and the ALU.

