# Ex2

In this exercise we will look at a release build of the `timed_loop` also found in (`d7020e_lab1`).

- Ex2 A1)

  Let us first have a look at the generated assembly.

  ```shell
  cargo objdump --example ex2 --release -- --disassemble > ex2.objdump
  ```

  In the generated `ex2.objdump`, locate the `timed_loop` function.

  [Paste assembly here]

```
0000014e <timed_loop>:
     14e: b580         	push	{r7, lr}
     150: 466f         	mov	r7, sp
     152: f44f 707a    	mov.w	r0, #0x3e8
     156: 3801         	subs	r0, #0x1
     158: bf00         	nop
     15a: d1fc         	bne	0x156 <timed_loop+0x8>  @ imm = #-0x8
     15c: bd80         	pop	{r7, pc}
```

  Explain in your own words how the loop counter was initialized to 10000. Hint, confer to the documentation of the instruction set [Cortex-M4](https://developer.arm.com/documentation/100166/0001/Programmers-Model/Instruction-set-summary/Table-of-processor-instructions?lang=en).

  [Your answer here]

  The loop counter is stored n `r0` and is initialized by `mov.w r0, #0x3e8`,
  which store 1000 in `r0`.

- Ex2 A2)

  Now its time (pun intended) to look at the timing estimation.

  ```shell
  cargo symex --example ex2 --release function timed_loop
  ```
  (This might take a while...)

  [Paste your result here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
        timed_loop
Named variables :

Function arguments:

Final state :
        Variables:
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R7)
                R0 :     Constant: 0b00000000000000000000001111101000
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Constant: 0b00000000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
        FP Variables:
        Register file:
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
        Flags:

Rounding mode : Ties toward zero


Execution took : 6007
Result: Success
```

  Explain in your own words, why only one path was reported.

  [Your answer here]

  The function will always do the exact same things so it's only one path.

  Do the number of assembly instructions match your expectations (relate to the generated assembly code).

  [Your answer here]

  The function is 3004 instructions long, but not all of them are 1 cycle so
  6007 looks ok.

  Do the number of cycles reported match your expectations. (Lookup the `nop`, `subs` and `b<cc>` instructions in [Cortex-M4](https://developer.arm.com/documentation/100166/0001/Programmers-Model/Instruction-set-summary/Table-of-processor-instructions?lang=en)).

  What do you find? (Hint, what is the assumption on `p` made by Symex.)

  [Your answer here]

  - push: 3
  - mov: 1
  - mov.w: 1
  - 1000 times:
      - subs: 1
      - nop: 1
      - bne: 1 + P
  - pop: 1 + 2 + P'

  To acheive about 6000 cycles, symex use P = 3 which is the worst case
  possible.

---

Learning outcomes:

In this exercise you have seen a simple example showing how `symex` can safely estimate the number of clock cycles executed along each path.

In general, the number of paths can be large, so we need additional tooling to collect and extract desired information, here we have just covered the basics.

This example highlights the problem with (commercial) closed source products. Here we cannot from the ARM documentation alone deduce a cycle accurate prediction of the pipeline filling and branch prediction.

One could potentially reverse engineer the pipeline design and predictor using cleverly designed tests/cycle accurate measurements.

However, a better solution is to leave closed source solutions in favour of open source implementations (e.g., RISC-V based). The downside is that initial time/cost will be higher (chip design is time consuming and costly). FPGAs (programmable logic) can often be used for prototyping and low volume production, but are always inferior when it comes to performance (clocks speed/power and per unit cost) compared to custom chips (ASICs).

The open source RISC-V based [Hippomenes](https://github.com/perlindgren/hippomenes) processor (developed at LTU) provides an executable (synthesizable) specification with fully predictable behavior, thus allows for exact cycle time analysis.
