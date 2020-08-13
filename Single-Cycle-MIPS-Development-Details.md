# Single Cycle MIPS Datapath

![](https://github.com/ChengWuCTW/MIPSProcessor/blob/master/images/single_cycle_datapath.png)

# Single Cycle MIPS Supported Instructions

| Instruction          | Meaning                               | Type  | Opcode     | Func      |
|----------------------|---------------------------------------|-------|------------|-----------|
| ADD                  | Add                                   | R     | 000000     | 100000    |
| ADDU                 | Unsigned Add                          | R     | 000000     | 100001    |
| SUB                  | Subtract                              | R     | 000000     | 100010    |
| SUBU                 | Unsigned Subtract                     | R     | 000000     | 100011    |
| AND                  | Bitwise AND                           | R     | 000000     | 100100    |
| OR                   | Bitwise OR                            | R     | 000000     | 100101    |
| SLL                  | Logical Shift Left                    | R     | 000000     | 000000    |
| SRL                  | Logical Shift Right                   | R     | 000000     | 000010    |
| SLT                  | Set to 1 if Less Than                 | R     | 000000     | 101010    |
| SLTU                 | Unsigned Set to 1 if Less Than        | R     | 000000     | 101011    |
| LW                   | Load Word                             | I     | 100011     | N/A       |
| SW                   | Store Word                            | I     | 101011     | N/A       |
| BEQ                  | Branch if Equal                       | I     | 000100     | N/A       |
| ADDI                 | Add Immediate                         | I     | 001000     | N/A       |
| ADDIU                | Unsigned Add Immediate                | I     | 001001     | N/A       |

# Single Cycle Control Signal

| Instruction          | regDst | regWrite | aluSrc | memWriteEn | memToReg | pcSrc | Branch |
|----------------------|--------|----------|--------|------------|----------|-------|--------|


