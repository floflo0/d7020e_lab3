# Ex1

In this exercise you will get familiar with the `symex` tool. It is still fairly primitive but shows the principles of symbolic execution, which is the point here.

The `cargo-symex` cli toll integrates as a sub-command `cargo symex`. You can invoke it with `--help` to get the set of features. For this lab you need to give the `--elf` option, since we want to analyze the code at binary level.

Run the tool:
```shell
cargo symex --example ex1 function get_sign
```

If you get an error at this point check the install instructions. If still does not work let me know on the discord and we'll figure out a solution.

- Ex1 A1)

[Paste your output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
        get_sign
Named variables :

Function arguments:

Final state :
        Variables:
                LR :     Constant: 0b11111111111111111111111111111110
                R7 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R7)
                R0 :     Solution: 0b01000000000000000000000000000010 (others possible)
                         Expression: BitwuzlaExpr(R0)
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                SP :     Constant: 0b00100000000001000000000000000000
                XPSR :   Constant: 0b00000000000000000000000000000000
        FP Variables:
        Register file:
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Constant: 0b00100000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b00000000110000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000001
                SP :     Constant: 0b00100000000001000000000000000000
        Flags:

Rounding mode : Ties toward zero


Execution took : 14
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <get_sign ()> -> [WARN]: PC : 0x1a2 -> in file library/core/src/num/imp/flt2dec/mod.rs on line 381: Forking due to conditional execution, both options are possible
Visited:
        get_sign
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                LR :     Constant: 0b11111111111111111111111111111110
                R7 :     Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R7)
                R0 :     Solution: 0b10000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R0)
                FPSCR :  Solution: 0b00000000100000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                SP :     Constant: 0b00100000000001000000000000000000
                XPSR :   Constant: 0b00000000000000000000000000000000
        FP Variables:
        Register file:
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Constant: 0b10100000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b00000000110000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b11111111111111111111111111111111
                SP :     Constant: 0b00100000000001000000000000000000
        Flags:

Rounding mode : Ties toward zero


Execution took : 14
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 2 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <get_sign ()> -> [WARN]: PC : 0x1a2 -> in file library/core/src/num/imp/flt2dec/mod.rs on line 381: Forking due to conditional execution, both options are possible
        <get_sign ()> -> [WARN]: PC : 0x1a6 -> in file library/core/src/num/imp/flt2dec/mod.rs on line 378: Forking due to conditional execution, both options are possible
Visited:
        get_sign
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                LR :     Constant: 0b11111111111111111111111111111110
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R7)
                R0 :     Constant: 0b00000000000000000000000000000000
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                SP :     Constant: 0b00100000000001000000000000000000
                XPSR :   Constant: 0b00000000000000000000000000000000
        FP Variables:
        Register file:
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Constant: 0b01100000000000000000000000000000
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
        Flags:

Rounding mode : Ties toward zero


Execution took : 14
Result: Success
```

  If everything worked out correctly `symex` will report three paths (PATH 0, PATH 1 and PATH 2).

  For each path it should report a `Final state` for the path: `Variables:` (reflecting the symbolic argument register(s)), and `Register File:` (the final values for each register being touched). You should also see the estimated (upper bound) execution time in CPU cycles.

- Ex1 A2)

  Each path returns with a value (as the function `get_sign` is returning an `i32` typed value). Arguments is stored in the `R0..R3` (additional arguments are passed on the stack). Results come in `R0, R1` (essentially following/extending on the C ABI). For more info you can look at e.g. [Arm Blog](https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/on-the-aapcs-with-an-application-to-efficient-parameter-passing), or even the ARM official spec [ARM ABI](https://github.com/ARM-software/abi-aa/releases), (but its a lot of info to dig through).

  The register values are written in binary, use a converter e.g., [RapidTables](https://www.rapidtables.com/convert/number/binary-to-decimal.html).

  For each path now look at the `Variables:` and `Register File:` and carefully match which reported path that corresponds to each path in the source code:

  Path 0

  [Which input value v as a signed integer in decimal]

  v = 0b01000000000000000000000000000010 = 1073741826

  [Which result value as a signed integer in decimal]

  output = 0b00000000000000000000000000000001 = 1

  Path 1

  [Which input value v as a signed integer in decimal]

  v = 0b10000000000000000000000000000011 = -2147483645

  [Which result value as a signed integer in decimal]

  output = 0b11111111111111111111111111111111 = -1

  Path 2

  [Which input value v as a signed integer in decimal]

  v = 0b00000000000000000000000000000000 = 0

  [Which result value as a signed integer in decimal]

  output = 0b00000000000000000000000000000000 = 0

- Ex1 B1)

  Now look at the function `addu`, it takes a single value, and returns a tuple (first element is the input value, second element is double its value).

  Run the example:

  ```shell
  cargo symex --example ex1 function addu
  ```

  [Paste output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
        addu
Named variables :

Function arguments:

Final state :
        Variables:
                XPSR :   Constant: 0b00000000000000000000000000000000
                R0 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R0)
                LR :     Constant: 0b11111111111111111111111111111110
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
        FP Variables:
        Register file:
                XPSR :   Solution: 0b00100000000000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b00000000110000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                SP :     Constant: 0b00100000000001000000000000000000
                R0 :     Solution: 0b00000000000000000000000000000111 (others possible)
                         Expression: BitwuzlaExpr(R0)
                R1 :     Solution: 0b00000000000000000000000000001000 (others possible)
                         Expression: BitwuzlaExpr((bvshl R0 #b00000000000000000000000000000001))
                LR :     Constant: 0b11111111111111111111111111111110
        Flags:

Rounding mode : Ties toward zero


Execution took : 7
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <addu ()> -> [WARN]: PC : 0x186 -> in file library/core/src/num/imp/flt2dec/mod.rs on line 578: Forking due to conditional execution, both options are possible
Visited:
        addu
        panic_const_add_overflow
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                XPSR :   Constant: 0b00000000000000000000000000000000
                R0 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R0)
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R7)
                LR :     Constant: 0b11111111111111111111111111111110
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                SP :     Constant: 0b00100000000001000000000000000000
        FP Variables:
        Register file:
                XPSR :   Constant: 0b10100000000000000000000000000000
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                SP :     Constant: 0b00100000000000111111111111111000
                R0 :     Constant: 0b00000000000000000000001000011100
                R7 :     Constant: 0b00100000000000111111111111111000
                LR :     Constant: 0b00000000000000000000000110011011
        Flags:

Rounding mode : Ties toward zero


Execution took : 17
Result: Failure panic
```

  Rust is designed for safety, so it generates a panic (by default) if an unsigned integer addition overflows (or rather wraps around under modular arithmetics).

  [Which input value in unsigned integer in decimal triggered the panic]

  v0 = 0b11111111111111111111111111111111 = 4294967295

  You should also have a success path.

  [Which input value in unsigned integer in decimal triggered the success path]

  v0 = 0b00000000000000000000000000000011 = 3

  [Which was the corresponding result (R1) expression? What does it mean?]

  R1 = Expression: BitwuzlaExpr((bvshl R0 #b00000000000000000000000000000001))

  It mean that R1 is equal to `R0 << 1`.

  Now fix the code such that it returns the `u32::MAX` in case the value would wrap. Hint, you can check operations implemented on the `u32` type by the `core` library in the docs, or use an `if then else` expression here.

  Run the example, to validate that there are no panics.

  How many paths did you have.

  [Your answer here]

  I have two path, one for the normal addition and one for the case where the
  addition overflow and `u32::MAX` is returned.

  Now let us analyze the paths.

  [Which input value in unsigned integer in decimal triggered a normal add]

  v0 = 0b01111111111111111111111111111111 = 2147483647

  [Which was the corresponding result (R1) expression? What does it mean? (HINT: (the Quantifier-Free Bit Vector (QF-BV) formulas)[https://smt-lib.org/logics-all.shtml#QF_BV] define common bitvector operations)]

  R1 = Expression: BitwuzlaExpr((bvadd R0 R0))

  It mean that R1 = R0 + R0.

  [Which input value in unsigned integer in decimal triggered a saturating add]

  v0 = 0b10000000000000000000000000000011 = 2147483651

  [Which was the corresponding result (R1) expression? What does it mean?]

  R1 = 0b11111111111111111111111111111111 = 4294967295

  It's `u32::MAX`.

  The saturating path should result in a constant R1 value, while the normal path should result in an expression for R1.
  Why is this?

  [Your answer here]

  On the normal path, the output depends on the function parameter so symex
  can't give a value. Whereas, in the saturating path, the returned value is
  always the u32 maximum so a constant.

  Add/commit/push as a new git branch `B1`.

- Ex1 B2)

  Now look at the function `addi`, it takes a single value, and returns a tuple (first element is the input value, second element is double its value).

  Run the example:

  ```shell
  cargo symex --example ex1 function addi
  ```

  [Paste output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
        addi
Named variables :

Function arguments:

Final state :
        Variables:
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R0 :     Solution: 0b11000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R0)
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Constant: 0b00000000000000000000000000000000
        FP Variables:
        Register file:
                R1 :     Solution: 0b10000000000000000000000000000000 (others possible)
                         Expression: BitwuzlaExpr((bvadd R0 R0))
                SP :     Constant: 0b00100000000001000000000000000000
                R0 :     Solution: 0b11000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R0)
                LR :     Constant: 0b11111111111111111111111111111110
                XPSR :   Solution: 0b00000000000000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                FPSCR :  Solution: 0b00000000110000000000000000000000 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 6
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <addi ()> -> [WARN]: PC : 0x170 -> in file library/core/src/num/imp/flt2dec/mod.rs on line 319: Forking due to conditional execution, both options are possible
Visited:
        addi
        panic_const_add_overflow
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                SP :     Constant: 0b00100000000001000000000000000000
                R0 :     Solution: 0b10111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R0)
                LR :     Constant: 0b11111111111111111111111111111110
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
        FP Variables:
        Register file:
                SP :     Constant: 0b00100000000000111111111111111000
                R7 :     Constant: 0b00100000000000111111111111111000
                XPSR :   Solution: 0b00110000000000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000001000000100
                LR :     Constant: 0b00000000000000000000000110000011
                R1 :     Solution: 0b01111111111111111111111111111110 (others possible)
                         Expression: BitwuzlaExpr((bvadd R0 R0))
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 16
Result: Failure panic
```

  Rust is designed for safety, so it generates a panic (by default) if a signed integer addition overflows.

  [Which input value in signed integer in decimal triggered the panic]

  v0 = 0b10111111111111111111111111111111 = -1073741825

  You should also have a success path.

  [Which input value in signed integer in decimal triggered the success path]

  v0 = 0b11000000000000000000000000000011 = -1073741821

  [Which was the corresponding result (R1) in signed decimal]

  R1 = 0b10000000000000000000000000000000 = -2147483648

  Now fix the code such that it returns the `i32::MAX` in case the value would overflow on the positive side and `i32::MIN` if it would overflow on the negative side. The ARMv7 instruction set offers a saturating add instruction, exposed by the `core` library through `i32::saturating_add`. This is one of the few instructions Symex does not yet support, you may look into extending Symex with support for saturating operations as a higher grade project. Hint, to avoid the saturating add instruction, you can use an `if then else` expression here.

  Run the example, to validate that there are no panics.

  How many paths did you have.

  [Your answer here]

  I have 3 paths.

  Now let us analyze the paths.

  [Which input value in signed integer in decimal triggered a normal add]

  v0 = 0b11111111111111111111111111111111 = -1

  [Which was the corresponding result (R1) expression? What does it mean?]

  R1 = Expression: BitwuzlaExpr((bvshl R0 #b00000000000000000000000000000001))

  It mean that R1 = R0 << 1

  [Which input value in unsigned integer in decimal triggered a positive saturating add]

  v0 = 0b01100000000000000000000000000011 = 1610612739

  [Which was the corresponding result (R1)?]

  R1 = 0b01111111111111111111111111111111 = 2147483647

  [Which input value in unsigned integer in decimal triggered a negative saturating add]

  v0 = 0b10000000000000000000000000000001 = -2147483647

  [Which was the corresponding result (R1)?]

  R1 = 0b10000000000000000000000000000000 = -2147483648

---

Learning outcomes:

The idea here is to exercise analysis, panic detection and avoidance (not necessarily coming up with the most effective solution possible).

The examples shown are trivial, you could probably have come up with panic:ing solutions by hand. However, for more complex examples `symex` holds your hand. Our tool will automatically find ALL paths that lead up to a panic, not relying on You to figure them out manually (by e.g., extensive unit testing).

Already at this point you have learned to reap the benefits of symbolic execution though the `symex` tool is in early stages.
