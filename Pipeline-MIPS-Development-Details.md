# Pipeline MIPS Processor Datapath

![](https://github.com/ChengWuCTW/MIPSProcessor/blob/master/images/pipeline_with_flush.png)

**NOTE:** "flush" signal was not used in this version of pipeline.

Image Credit: [HackMD](https://hackmd.io/@8bFA57f7SRG-K7AAT8s62g/ryv1NT3S#%E7%AC%AC18%EF%BD%9E21%E8%AC%9B-Pipelining-75)

# Pipeline MIPS Processor with hazard + forward unit

![](https://github.com/ChengWuCTW/MIPSProcessor/blob/master/images/pipeline_datapath.png)

Image Credit: [UWashington CSE378](https://courses.cs.washington.edu/courses/cse378/09wi/lectures.html)

# Pipeline MIPS Supported Instructions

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

# Modules Development

Most modules used in this pipeline version are transferred from the single-cycle version. The following section will document only any new modules or modified modules.

## Register

The implementation of the register module is pretty much the same as the original implementation. However, as seen in the datapath above, the pc register must take in an extra `stall` signal from the hazard unit. Therefore, the condition for the module becomes

```
    always @(*)
    begin
        if(rst)
            q <= 0;
        else if(!stall)
            q <= q;
        else
            q <= d;
    end
```

**NOTE:** The reason it checks for `!stall` is because the hazard unit outputs a `1` for stalling and the `stall` parameter value was negated before being passed in. Therefore, the extra negation is to undo the negation from before. **This will be changed later, but as of right now it works**

## IF/ID Register

The IF/ID register module is one of the four pipeline register modules. Since this is a register module, it will require the usual `clk` and `rst` input. Aside from those two, from the datapath the IF/ID register modules also takes in `stall`, `IF pcAdd4`, `IF instruction` and outputs `ID pcAdd4`, `ID instruction`.

The implementation of the IF/ID register module differs slightly from the other pipeline register modules. This is because of the extra `stall` signal it takes in. When a `stall = 1` signal comes in from the hazard unit, the pipeline modules must **stall** the instruction. To achieve stalling, the module essentially just repeat the output.

```
    always @(posedge clk)
    begin
        if(rst)
        begin
            pcPlus4_ID <= 0;
            instr_ID <= 0;
        end
        else if (stall)
        begin
            pcPlus4_ID <= pcPlus4_ID;
            instr_ID <= instr_ID;
        end
        else
        begin
            pcPlus4_ID <= pcPlus4_IF;
            instr_ID <= instr_IF;
        end
    end
```

## ID/EX Register

The ID/EX register module is one of the four pipeline register modules. As with every other register modules, it is implemented with DFF so it takes in a `clk` and `rst` input. The ID/EX register module is not complicated. From the datapath shown above, it takes in `ID regFileDataOne`, `ID regFileDataTwo`, `ID signExtImmed` and all the control signals from the *control unit*. It will output `EX regFileDataOne`, `EX regFileDataTwo`, `EX signExtImmed` as well as the control signals. At every cycle, it will load the values from the current pipeline stage onto the next pipeline stage.

**NOTE:** For the list of control signals the ID/EX register modules take, please consult the actual code file.

```
    always @(posedge clk)
    begin
        if(rst)
        begin
            <input signals> = 0;
        end
        else
        begin
            <input signals> = <output signals>
        end
    end
```

## EX/MEM Register

Like the ID/EX register modules, it is also one of the pipeline register modules. As a register modules, it takes in the usual `clk` and `rst` inputs. It also take in the necessary control signals for subsequent stages and the `alu result`. The EX/MEM register module also simply take in values from the current pipeline stage for the next pipeline stage.

**NOTE:** For the list of control signals the EX/MEM register modules take, please consult the actual code file.

```
    always @(posedge clk)
    begin
        if(rst)
        begin
            <input signals> = 0;
        end
        else
        begin
            <input signals> = <output signals>
        end
    end
```

## MEM/WB Register

This register modules is the same as the other pipeline register modules. It takes in `clk`, `rst`, `control signals` and `inputs from the current pipeline stage`. The output is essentially the values needed for the following pipeline stage.

**NOTE:** For the list of control signals the MEM/WB register modules take, please consult the actual code file.

```
    always @(posedge clk)
    begin
        if(rst)
        begin
            <input signals> = 0;
        end
        else
        begin
            <input signals> = <output signals>
        end
    end
```

## Comparator

The comparator module is not a very hard module to write. It will take in input `a` and `b` and compare to see if they are equal. The output is a 1 bit output of `1` or `0`. This module has a `parameter n = 32` to allow modifiable length for `a` and `b`.

```
    parameter n = 32;
    input [n-1:0] a, b;
    output equal;

    assign equal = (a == b) ? 1'b1 : 1'b0;
```

## Forwarding Unit

The forwarding unit is one of the essential modules for pipeline. The forwarding unit is used when a data hazard occurs. A data hazard can occur when instructions access registers that have yet to be updated. It allows "forwarding" of values from previous instruction onto dependent instructions. 



## Hazard Unit (Stall Unit)

The hazard unit is one of the essential modules for pipeline. This unit is also called the **stall unit**. It is often used in conjunction with the forwarding unit. This unit essentially indicate whether the processor needs to stall out subsequent instruction as data cannot be forwarded since it will not be available early enough.

## Core
 