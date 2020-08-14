# Single Cycle MIPS Datapath

![](https://github.com/ChengWuCTW/MIPSProcessor/blob/master/images/single_cycle_datapath.png)

Image Credit: [UWashington CSE378](https://courses.cs.washington.edu/courses/cse378/09wi/lectures/lec07.pdf)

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

Credit: [MIPS Assembly Instruction Formats](https://en.wikibooks.org/wiki/MIPS_Assembly/Instruction_Formats)

# Single Cycle Control Signals

| Instruction | regDst | regWrite | aluSrc | memWriteEn | memToReg | Branch |
|-------------|--------|----------|--------|------------|----------|--------|
| ADD         | 1      | 1        | 0      | 0          | 0        | 0      |
| ADDU        | 1      | 1        | 0      | 0          | 0        | 0      |
| SUB         | 1      | 1        | 0      | 0          | 0        | 0      |
| SUBU        | 1      | 1        | 0      | 0          | 0        | 0      |
| AND         | 1      | 1        | 0      | 0          | 0        | 0      |
| OR          | 1      | 1        | 0      | 0          | 0        | 0      |
| SLL         | 1      | 1        | 0      | 0          | 0        | 0      |
| SRL         | 1      | 1        | 0      | 0          | 0        | 0      |
| SLT         | 1      | 1        | 0      | 0          | 0        | 0      |
| SLTU        | 1      | 1        | 0      | 0          | 0        | 0      |
| LW          | 0      | 1        | 1      | 0          | 1        | 0      |
| SW          | 0      | 0        | 1      | 1          | 0        | 0      |
| BEQ         | 0      | 0        | 0      | 0          | 0        | 1      |
| ADDI        | 0      | 1        | 1      | 0          | 0        | 0      |
| ADDIU       | 0      | 1        | 1      | 0          | 0        | 0      |

**NOTE:** pcSrc = zero & branch

# Modules Development
## ALU

For the ALU module, it will be based on the MIPS instruction R-type encoding which has the following format:

```
-------------------------------------------------------------------------------------------------------------------------
| Opcode (6 bits) | Src Reg 1 (5 bits) | Src Reg 2 (5 bits) | Dst Reg (5 bits) | Shift amount ( 5 bits) | func (6 bits) |
-------------------------------------------------------------------------------------------------------------------------
```

Using func, we can figure out what arithmetic operation the ALU will need to perform. These are listed in the section above under "Supported Instruction".

Although, it seems like the ALU will need to support 10 types of operation, it actually only need to support 8 types of operation. This is because ADDU and SUBU can be handled by verilog itself, so we can group it with ADD and SUB respectively. Additionally, SLTU technically can also be grouped with SLT, but, we will leave it separated to allow ALU operation to be a power of 2. Like the adder module, we can let verilog handle some of the operation as well to simplify the verilog code we write. The ALU module is a combinational logic module. This means it can be implemented like how we have done the other combinational modules in the verilog practice and use `always @(*)` and `case`.

```
    input [31:0] a, b;
    input [2:0] func;
    input [4:0] shamt;
    output reg [31:0] res;
    output zero;

    always @(*)
    begin
        case (func)
        0: res = a + b;
        1: res = a - b;
        2: res = a & b;
        3: res = a | b;
        4: res = b << shamt;
        5: res = b >> shamt;
        6: res = (signed(a) < signed(b)) ? 1'b1 : 1'b0;
        7: res = (a < b) ? 1'b1 : 1'b0;
        endcase
    end
    assign zero = (res == 32'd0) ? 1'b1 : 1'b0;
```

## SLL2

The Shift Left 2 module is one of the easier module to complete. From the datapath, it can be seen that it takes in the sign extended value and shift logical shift it left by 2 bits.

```
    input [31:0] sign_ext_value;
    output [31:0] result;
    assign result = sign_ext_value << 2;
```

## Sign Extension

The Sign Extension module is one of the easier module to complete. As the name of the module states, it takes a 16 bits value and extend it to 32 bits by replicating the 16 bits' MSB to fill in extended portion.
 
```
    input [15:0] a;
    output [31:0] y;
    assign y = {{16{a[15]}}, a};
```

## ROM

The instruction memory module is also called the ROM module. For this module, it is assumed that instruction is already pre-loaded and it will only read the loaded instruction. Nothing in the datapath will change the pre-loaded instructions.

Similar to the RAM module, the ROM module will also take in `n` lines of instructions which are `n` bits long. In this case, each instruction is 32 bits long and has `n` lines of instructions. Therefore, we can specify 2 default parameters which can be overwritten in the `core` module.

Now, for the sake of simplicity and modularity, instructions are loaded using an instruction text file `instr.txt`. From the datapath diagram, it is obvious that the ROM module will take in an input of `pc` and output an `instruction`. As we have learned, MIPS is byte-addressable and 32 bits long. Hence, to get from the current instruction to the next, it is offset by 4. Therefore, `pc` goes up like such `0 -> 4 -> 8 -> c -> 10` in hex. We will divide `pc` by 4 in order to translate `pc` from multiple of 4 to index `0,1,2,3,4...` to grab the appropriate line from the 2D array.

**NOTE:** instruction memory is a combinational logic block so there is no need for `clk` signal. This is because instruction is based on where pc points to, so instruction is a `f(pc)`.

```
    parameter n = 32;
    parameter depth = 256;
    input [n-1:0] pc;
    output reg [n-1:0] instruction;

    reg [n-1:0] instrMem [depth-1:0];

    initial
    begin
        $readmemh("instr.txt", instrMem);
    end

    always @(*)
    begin
        instruction <= instrMem[pc/4];
    end
```

## RAM

The data memory module is also called the RAM module. Since it is a memory module, this is also a sequential logic component. Therefore, it will be required taking in an input of `clk`. From the diagram above, the RAM module also have `address`, `writeEn`, `dataIn` as the inputs and `dataOut` as the output.

Similar to the register file module, the RAM module also has to take in `n` lines of addressable memory space which are `n` bits wide. In this case, the RAM module has to take in 32 bits wide and still `n` lines of addressable memory. Thus, we can specify 2 default parameters which can be overwritten in the `core` module.

Now, all that's left is knowing that the module will only perform action on the positive edge of `clk`. In addition, it will only write `dataIn` into a memory specified by `address` when `writeEn` is equal to 1 while `dataOut` will always get a value regardless as the memory write back will be determined with a mux. Therefore, it does not matter if `dataOut` is read as `32'hxxxxxxxx` if there is no need for it.

```
    parameter n = 32;
    parameter depth = 256;
    input clk, writeEn;
    input [n-1:0] address, dataIn;
    output [n-1:0] dataOut;
    reg [n-1:0] dataMem [depth-1:0];

    always @(posedge clk)
    begin
        if (writeEn)
            dataMem[address] <= dataIn;
    end
    assign dataOut = dataMem[address];
```

## Register

The register module is very much like how we have implemented the register module back in the verilog practice repo. Since it is a sequential logic module, it will need clk and rst. We almost always use DFF to implement register, therefore, we will need input data `d` and output data `q`. Like any sequential logic block, it will perform action on the positive edge of `clk`. We will use synchronous reset when reset equals 1.

```
    input [31:0] d;
    input clk, rst;
    output reg [31:0] q;

    always @(posedge clk)
    begin
        if (rst)
            q <= 32'd0;
        else
            q <= d;
    end
```

## Register Files

The register file module is a little bit more lengthy but are coded similar to the register module. Like the register module, it is a sequential logic block. Hence, it will need `clk` and `rst` signal. The register file module also needs to take in `readRegister1`, `readRegister2`, `writeRegister`, `writeData`, `regWrite` and output `readData1`, `readData2` as seen in the diagram above.

MIPS has 32 addressable registers which are each 32 bits wide. Hence, we will need to instantiate 2D array which is 32x32. Like the register module, it will only perform action at the positive edge of `clk` and will reset the 2D array when reset = 1.

**NOTE:** register 0 of the 32 addressable registers is always going to have the value of `0`. This cannot be changed. Hence, register[0] will be initialized with `32'd0` always.

```
    input clk, rst, regWrite;
    input [4:0] readRegister1, readRegister2, writeRegister;
    input [31:0] writeData;
    output [31:0] readData1, readData2;
    reg [31:0] register [31:0]

    integer i;

    always @(posedge clk)
    begin
        register[0] = 32'd0;
        if (rst)
            for(i = 0; i < 32; i = i + 1)
                register[i] <= 32'd0;
        else if (regWrite)
            register[writeRegister] <= writeData;
    end
    assign readData1 = register[readRegister1];
    assign readData2 = register[readRegister2];
```

## MUX

The Mux module can be accomplished using if-else or case statement. From the datapath, only 2:1 Mux is needed. Hence, I used ternary operator to create the 2:1 Mux. In addition, the mux has to take in different length of bits. Therefore, we can change length of bits taken and returned by using a default `parameter` and overriding the value in the `core` module.

```
    parameter n = 32;
    input [n-1:0] d0, d1;
    input sel;
    output [n-1:0] out;
    assign out = (sel) ? d1 : d0;
```

For a 4:1 Mux, we can use case statement like below

```
    parameter n = 32;
    input [n-1:0] d0, d1, d2, d3;
    input sel;
    output [n-1:0] out;
    always @(*)
    begin
        0: out <= d0;
        1: out <= d1;
        2: out <= d2;
        3: out <= d3;
    end
```

## Adder

The adder module is similar to what was previously practiced. However, instead of implementing using logic gates explicitly, we can write it similar to how we would write it in any higher level languages and let verilog do the rest. Similar to mux, we also would need the adder to return any length of bits. Hence, it will also accept also have a default `parameter` which can be overwritten if needed.

```
    parameter n = 32;
    input [n-1:0] a, b;
    output [n-1:0] res;
    assign res = a + b;
```

## Control Unit

The control unit module can be considered as the "brain" of the MIPS Process in a way. Based off of `Opcode` and `func` from the instruction, it will determine what to set the muxes and what operation the ALU will need to perform to calculate the proper result. In a sense, the control unit can be the trickiest module.

The section below will roughly explain the rational of the control signals behind each encoding

### R-type encoded instruction

R-type encoded instructions have `Opcode` of `000000`. The encoding can be seen from the "ALU" section above. For R-type, we need `regDst = 1` as we want to use `I[25:21], I[20:16], I[15:11]` for `rs, rt, rd` respectively. We also need `regWrite = 1` as the instruction is writing to `rd` at the end. Next, we want `aluSrc = 0` to use the data read from `rt` instead of the sign extended value for ALU operation. We are not writing to data memory nor are we using the data we read from data memory. Therefore, `memWriteEn = 0` and `memToReg = 0`. Lastly, branching is not a R-type instruction, so `branch = 0`.

### I-type encoded instruction
#### LW

`LW` has `Opcode` of `100011`. For I-type, we need `regDst = 0` as `rt` is the destination register. Since `LW` is loading a word from memory onto register, so `regWrite = 1`. We are using the "address" (sign extended value) as the second operand of the ALU module, thus, `aluSrc = 1`. `LW` does not write to the data memory so `memWriteEn = 0`. However, we do wish to use the value read from data memory, `memToReg = 1`. Lastly, `LW` is not a branching instruction, so `branch = 0`.

Additionally, `aluOp = 000`

#### SW

`SW` has `Opcode` of `101011`. For I-type, we need `regDst = 0` as `rt` is the source register for `SW`. Since `SW` is storing a word into memory from the register, so `regWrite = 0` as it is not writing to a register. However, since it is I-type instruction, `aluSrc = 1` as the second operand of the ALU module needs to be the "address" (sign extended value). `SW` is storing a word into data memory, so `memWriteEn = 1`. Since the instruction is not reading from data memory, `memToReg = 0`. Lastly, `SW` is not a branching instruction so `branch = 0`.

Additionally, `aluOp = 000`

#### BEQ

`BEQ` has `Opcode` of `000100`. For I-type, it needs `regDst = 0`. `BEQ` does not write to registers so `regWrite = 0`. Since `BEQ` will branch when `rs` and `rt` are equal, so `aluSrc = 0`. Since `BEQ` does not write to data memory nor does it read from data memory, `memWriteEn = 0` and `memToReg = 0` respectively. `BEQ` is a branching instruction so `branch = 1`.

Now, the branching instruction will use `aluOp = 001`. This is because it will use subtraction to determine if the values read from the 2 registers are equal or not using the `zero` flag. If `aluData1` and `aluData2` are equal, then `zero = 1` otherwise `zero = 0`. Lastly, to determine whether instruction will branch or not, `pcSrc = zero & branch`.

#### ADDI

`ADDI` has `Opcode` of `001000` while `ADDIU` has `Opcode` of `001001`.

`ADDI` and `ADDIU` are an I-type instruction, so `regDst = 0`. Both are writing to the register so `regWrite = 1`. As previously stated, `ADDI` and `ADDIU` are I-type instruction so it will operate using the provided data (sign extended value), thus `aluSrc = 1`. `ADDI` and `ADDIU` are not writing to data memory nor reading from data memory, so `memWriteEn = 0` and `memToReg = 0` respectively. Lastly, both are not branching instruction so `branch = 0`.

Additionally, `aluOp = 000`

## Core

The core module is essentially just wiring up the datapath by tying the different pieces together and forming the overall MIPS Processor core. In this module, it will essentially pass in all the wires to the necessary modules seen in the diagram above.

```
    Control Unit
    Instruction Memory
    PC - (including instruction fetch modules)
    Register Files
    ALU
    Data Memory
```

For the core module, it will take in `clk` and `rst` as input while outputting all necessary information for debugging of the processor's correctness. Below is a list of outputs used:

```
pc
instr
regDataOne
regDataTwo
writeData
regFileWriteReg
aluDataTwo
aluRes
zero
memReadData
pcSrc
regDst
regWrite
aluSrc
memToReg
memWriteEn
aluOp
sign_ext_immediate
sll_sign_ext_immediate
```

These outputs are taken based off the datapath diagram.

