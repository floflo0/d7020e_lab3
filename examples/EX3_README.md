# Ex3

In this example we will see how we can model hardware, and verify that the user program accesses the hardware correctly.

Let us assume that we want to model a very simple device, with the following specification:

- State

  - The device holds an internal buffer of 8 bytes (`buffer`):

  - The device holds an internal byte sized register (`read_pos`) pointing to the next byte to read from the internal buffer.

- Functionality

  - The device has a byte sized register `received` which contains the number of bytes received. Reading the `received` register resets the `read_pos` register.

- The device has a byte sized register `data` which returns the value from the internal buffer at the `read_pos` index. Reading the `data` register increments the `read_pos` register.

We model the internal state of the device by:

```rust
struct Device {
    buffer: [u8; 8],
    read_pos: u8,
}
```

And we make a first attempt to model the functionality by:

```rust
// Model of the Device functionality
impl Device {
    fn received(&mut self) -> u8 {
        self.read_pos = 0; // we reset the read_pos

        // we return an unknown number of bytes received
        u8::any()
    }

    fn data(&mut self) -> u8 {
        let r = self.buffer[self.read_pos as usize];
        self.read_pos += 1;
        r
    }
}
```

Looking at the model we see:

- `received` resets the `read_pos` and returns an unknown value (modeling that the number of bytes to be read is unknown).

- `data` returns the buffered value and increments the `read_pos`.

Let's see how this pans out, in `device_test`.

```rust
pub fn device_test() {
    let mut device = Device {
        buffer: [0; 8],
        read_pos: 0,
    };

    let received = device.received();
    for i in 0..received {
        let _data = device.data();
    }
}
```

First we construct our fake device and read the `received` register into `n`.

Then read the `data` register `n` times (but we don't do anything with the read data).

- Ex3 A1)

  Run the test.

  ```shell
  cargo symex --example ex3 --release function device_test
  ```

  [Paste your output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000110110101
                R1 :     Constant: 0b00000000000000000000000000000001
                XPSR :   Constant: 0b00000000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00100000000000111111111111100111
                R11 :    Solution: 0b00000000000000000000000000000110 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 52
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
        panic_bounds_check
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Solution: 0b10001011 (others possible)
                         Expression: BitwuzlaExpr(any_0)
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000110011001
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000000111111111111010000
                FPSCR :  Solution: 0b00000000110000000000000000000110 (others possible)
                         Expression: Large symbolic expression
                R6 :     Constant: 0b00000000000000000000000000001000
                R4 :     Constant: 0b00100000000000111111111111011000
                R5 :     Solution: 0b00000000000000000000000010001110 (others possible)
                         Expression: Large symbolic expression
                R7 :     Constant: 0b00100000000000111111111111010000
                R0 :     Constant: 0b00000000000000000000000000001000
                R11 :    Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: BitwuzlaExpr(R11)
        Flags:

Rounding mode : Ties toward zero


Execution took : 285
Result: Failure (panic) bounds check failed

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 2 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000001111 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00001000
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000000101 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000001100 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000000000 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000001111 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000001111 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000001111 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000001111 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000001010 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 264
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 3 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000001001 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000111
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000001010 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000000000 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000001010 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000001010 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000001010 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000001001 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000001001 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000001001 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000001001 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000011000 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 237
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 4 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000011011 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000110
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000011000 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000001000 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000011000 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000011000 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000011000 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000001011 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000011011 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000011011 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000011011 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000011011 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000011110 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 210
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 5 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000011101 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000101
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000011110 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000001000 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000011110 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000011110 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000011110 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000001101 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000011101 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000011101 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000011101 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000011101 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000010100 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 183
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 6 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000010111 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000100
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000010100 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000001110 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000010100 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000010100 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000010100 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000001011 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000010111 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000010111 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000010111 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000010111 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000010010 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 156
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 7 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000010001 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000011
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000010010 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000001011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000010010 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000010010 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000010010 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000001000 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000010001 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000010001 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000010001 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000010001 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000110000 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 129
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 8 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b00000000000000000000000000110011 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000010
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b00000000000000000000000000110000 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b00000000100000000000000000000011 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b00000000000000000000000000110000 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b00000000000000000000000000110000 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b00000000000000000000000000110000 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b00000000110000000000000000000011 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b00000000000000000000000000110011 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b00000000000000000000000000110011 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b00000000000000000000000000110011 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b00000000000000000000000000110011 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b00000000000000000000000000110110 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 102
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 9 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
        <device_test ()> -> [WARN]: PC : 0x1b8 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as bo
th paths in ITE instruction is possible
        <device_test ()> -> [WARN]: PC: 0x1c8: Forking paths due to conditional branch
Visited:
        device_test
        symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
        symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
Constraints:

        [CONSTRAINT]: un_named = 0x1
Named variables :

Function arguments:

Final state :
        Variables:
                SP :     Constant: 0b00100000000001000000000000000000
                R11 :    Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R11)
                any_0 :  Constant: 0b00000001
                R2 :     Constant: 0b00000000000000000000000000000000
                LR :     Constant: 0b11111111111111111111111111111110
                R0 :     Constant: 0b00000000000000000000000000000000
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R7)
                XPSR :   Constant: 0b00000000000000000000000000000000
                R1 :     Constant: 0b00000000000000000000000000000001
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(FPSCR)
                R4 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R4)
                R6 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R6)
                R5 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: BitwuzlaExpr(R5)
        FP Variables:
        Register file:
                LR :     Constant: 0b00000000000000000000000111000101
                R1 :     Constant: 0b00100000000000111111111111011000
                R2 :     Constant: 0b00000000000000000000000000000000
                XPSR :   Constant: 0b01100000000000000000000000000000
                SP :     Constant: 0b00100000000001000000000000000000
                FPSCR :  Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R6 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R4 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R5 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R7 :     Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
                R0 :     Constant: 0b00000000000000000000000000000000
                R11 :    Solution: 0b11111111111111111111111111111111 (others possible)
                         Expression: Large symbolic expression
        Flags:

Rounding mode : Ties toward zero


Execution took : 75
Result: Success
```

  One of the paths through the program should have led to a panic. (if not go back and check, if still no panic let me know on Discord).

- Ex3 A2)

  So why did the test fail?

  Well, the test itself seems simple enough (nothing that can go wrong here really.)

  However, on closer inspection, we find an error in our model of the functionality. Implicit to the specification, the number of bytes received must be less or equal to 8 (since we have just an 8 byte buffer right).

  Let's fix this problem by the uncommenting the `assume(n <= 8)` statement.

  Now let's try again:

  ```shell
  cargo symex --example ex3 --release function device_test
  ```

  [Paste your output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000001
		R5 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00000000000000000000000000000001
		XPSR :	 Constant: 0b00100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111000101
		FPSCR :	 Solution: 0b00000000110000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 77
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00001000
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 289
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 2 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000111
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 262
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 3 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000110
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000000000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 235
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 4 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000101
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000001000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000001011 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 208
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 5 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000100
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000001000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000001101 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 181
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 6 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000011
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000001110 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000001011 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 154
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 7 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000010
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000001011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000001000 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 127
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 8 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test ()> -> [WARN]: PC : 0x1c4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test ()> -> [WARN]: PC: 0x1d4: Forking paths due to conditional branch
Visited:
	device_test
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R11 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R11)
		any_0 :	 Constant: 0b00000001
		R1 :	 Constant: 0b00000000000000000000000000000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		R4 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R0 :	 Constant: 0b00100000000000111111111111100111
		R5 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R6 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		FPSCR :	 Solution: 0b00000000100000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
	FP Variables:
	Register file:
		R6 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		R0 :	 Constant: 0b00000000000000000000000000000000
		R5 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R2 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R11 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000000111010001
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
	Flags:

Rounding mode : Ties toward zero


Execution took : 100
Result: Success
```

  Now the test should pass!!! (As usual, if your result differ check again, and let me know on Discord if there is a problem.)

- Ex3 A3)

  Now, let's have a look of a user program that computes the sum of the data received `device_test_sum`. In the `Cargo.toml` we have enabled overflow checking, to ensure that the summation does not overflow.

  ```toml
  [profile.release]
  overflow-checks = true
  ```

  Now, let's see what happens:

  ```shell
  cargo symex --example ex3 --release function device_test_sum
  ```

  [Your output here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 0 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000000
		R4 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000001011
		R6 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00000000000000000000000000000001
		R4 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b00100000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 78
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00001000
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000000110 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000001100 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 322
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 2 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000111
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000001010 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 291
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 3 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000110
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000000000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000001001 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000011000 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 260
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 4 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000101
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000001000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000011011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000001011 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000011110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 229
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 5 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000100
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000001000 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000011101 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000001101 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000010100 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 198
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 6 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000011
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000001110 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000010111 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000001011 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000010010 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 167
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 7 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000010
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000001011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000010001 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000001000 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000110000 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 136
Result: Success

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 8 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC : 0x20a -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/iter/range.rs on line 1103: Forking as both paths in ITE instruction is possible
	<device_test_sum ()> -> [WARN]: PC: 0x224: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R5 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R5)
		R8 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R8)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		R1 :	 Constant: 0b00000000000000000000000000000001
		SP :	 Constant: 0b00100000000001000000000000000000
		R7 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R7)
		any_0 :	 Constant: 0b00000001
		R2 :	 Constant: 0b00000000000000000000000000000000
		R4 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R4)
		FPSCR :	 Solution: 0b00000000100000000000000000000011 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		R6 :	 Solution: 0b00000000000000000000000000110011 (others possible)
			 Expression: BitwuzlaExpr(R6)
		LR :	 Constant: 0b11111111111111111111111111111110
		R0 :	 Constant: 0b00100000000000111111111111100111
	FP Variables:
	Register file:
		FPSCR :	 Solution: 0b00000000110000000000000000000011 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		LR :	 Constant: 0b00000000000000000000001000010111
		R6 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		R8 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		R1 :	 Constant: 0b00100000000000111111111111011000
		R4 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Solution: 0b00000000000000000000000000110110 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000001000000000000000000
		R0 :	 Constant: 0b00000000000000000000000000000000
		XPSR :	 Constant: 0b01100000000000000000000000000000
		R2 :	 Constant: 0b00000000000000000000000000000000
	Flags:

Rounding mode : Ties toward zero


Execution took : 105
Result: Success
```

  In this case you should now have got 9 paths (as usual, if not double check and report problems.)

  The paths obtained relate to the number for bytes received, 0 bytes, 1 byte, 2 bytes, up to 8. (9 in total).

- Ex3 A4)

  Now let's return to our model of the device. On `reset` the data buffer is initialized to 0, and it stays 0 unless we tell it otherwise. Implicit in the specification the values held in the buffer will of course change (else there is not much use of this device, right). So let us model that!

  Uncomment the code:

  ```Rust
  assume(n <= 8);
  for v in self.buffer[0..n as usize].iter_mut() {
    *v = u8::any()
  }
  ```

  We have received an unknown number of bytes `n` under the assumption that `n <= 8`.

  We now iterate over the first `n` elements of the buffer and assign each element an unknown value.

  Let's see how this goes down.

  ```
  cargo symex --example ex3 --release function device_test_sum
  ```

  How many paths did you obtain?

  [Your answer here]

  I get 37 paths.

  At this point you should have obtained a significant number of paths, many of them failing with a panic. (If not double check and report.)

  Now re-run the test but pipe it to a file:

  ```shell
  cargo symex --example ex3 --release function device_test_sum > ex3_fail.txt
  ```

  Now, take a close look at the generated file and identify the first path that led to a panic.

  [Past your first failing path here]

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ PATH 2 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Logs:
	<device_test_sum ()> -> [WARN]: PC: 0x2be: Forking paths due to conditional branch
	<device_test_sum ()> -> [WARN]: PC : 0x2d4 -> in file /home/floris/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/slice/iter/macros.rs on line 180: Forking paths due to conditional branch
Visited:
	device_test_sum
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	assume
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic<core::mem::maybe_uninit::MaybeUninit<u8>>
	symbolic_size<core::mem::maybe_uninit::MaybeUninit<u8>>
	panic
	panic_fmt
Constraints:

	[CONSTRAINT]: un_named = 0x1
Named variables : 
	
Function arguments: 
	
Final state : 
	Variables:
		R8 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R8)
		R7 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R7)
		XPSR :	 Constant: 0b00000000000000000000000000000000
		SP :	 Constant: 0b00100000000001000000000000000000
		any_1 :	 Solution: 0b10000011 (others possible)
			 Expression: BitwuzlaExpr(any_1)
		R5 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R5)
		any_0 :	 Constant: 0b00000010
		R0 :	 Constant: 0b00100000000000111111111111100110
		any_2 :	 Solution: 0b11111111 (others possible)
			 Expression: BitwuzlaExpr(any_2)
		R1 :	 Constant: 0b00000000000000000000000000000001
		FPSCR :	 Solution: 0b00000000100000000000000000000101 (others possible)
			 Expression: BitwuzlaExpr(FPSCR)
		LR :	 Constant: 0b11111111111111111111111111111110
		R6 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R6)
		R2 :	 Solution: 0b00000000000000000000000010000110 (others possible)
			 Expression: Large symbolic expression
		R4 :	 Solution: 0b00000000000000000000000000001111 (others possible)
			 Expression: BitwuzlaExpr(R4)
	FP Variables:
	Register file:
		R1 :	 Constant: 0b00100000000000111111111111011000
		R6 :	 Constant: 0b00100000000000111111111111011000
		LR :	 Constant: 0b00000000000000000000001111000111
		XPSR :	 Constant: 0b10000000000000000000000000000000
		R4 :	 Constant: 0b00000000000000000000000000000001
		R0 :	 Solution: 0b11000011000000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		SP :	 Constant: 0b00100000000000111111111111010000
		R2 :	 Solution: 0b00000000000000000000000011111011 (others possible)
			 Expression: Large symbolic expression
		FPSCR :	 Solution: 0b00000000110000000000000000000000 (others possible)
			 Expression: Large symbolic expression
		R5 :	 Solution: 0b00000000000000000000000110000011 (others possible)
			 Expression: Large symbolic expression
		R7 :	 Constant: 0b00100000000000111111111111010000
		R8 :	 Constant: 0b00000000000000000000000000000010
	Flags:

Rounding mode : Ties toward zero


Execution took : 193
Result: Failure panic
```

  Under `Variables:` for each path you will find the assigned registers and a set of `any` marked symbolic values. The `any` values are introduced in the `Device` model.

  As seen, the number of generated `any` values differs between reported paths.

  Explain in your own words for any given path what the first `any` represent and how the remaining number of `any` values related to the first. Also, explain why some paths succeed while other's fail.

  Hint 1: look at the device model code. Where do we introduce symbolic (`any()`) values and in what order. You should be able to see the structure here. Also look at the previous (succeeding) paths, for further context.

  Hint 2: what could possibly go wrong in the test? The critical operation here is the `sum += device.data()`.

  [Your answer here]

  The `any_0` is the number of any value initialized in the buffer. In Path 2,
  `any_0` = 2 and there 2 more any value. The path fail because, adding any
  values may cause overflow.


- Ex4 A5)

  With this analysis at hand, we should now be able to fix the problem in the test. (The model is not wrong here, the problem was in the test.)

  Apply the patch needed, and confirm that you get 9 succeeding paths.

  Check-in both this file and the updated `ex3` file.

---

## Learning outcomes

Although the device has a trivial specification, the example show that we can both create a model of a specification and verify that an application (in this case `device_test`) is correctly using the hardware model.

Now, have a look at the errata for the [52840 v3 Errata](https://docs.nordicsemi.com/bundle/errata_nRF52840_Rev3/page/ERR/nRF52840/Rev3/latest/err_840.html) (a 40 page document), and you will find numerous examples where design errors have slipped through testing. Notice, this is the 3rd revision in production and the 7th iteration of the chip including Engineering samples. Still it takes 40 pages to list the remaining bugs and suggest mitigations.

So, why are the chips produces still broken? (Nordic knows what's wrong, right...) There are numerous reasons, one is cost (taping out a new chip is costly), but more importantly, customers (product owners) are already shipping products based on the broken chips (and learned to live with them). Juggling firmware in a C/C++ based firmware workflow is already a scary proposition - adding further complexity by taking fine grained chip versioning (stepping) into account would make the situation even worse. Thus, for a customer it is typically "safer" to live with the bugs than to maintain different firmware functionality dependent on chip version. (If it ain't totally broken - don't fix it.) This is of course far from ideal as the performance suffers (not being able to utilize the device to its full potential, moreover, the mitigations (software workarounds), may impose further overhead).

Notice here: The verification approach we have taken here focus the functional properties modelled as state and state transitions, and as such does not cover extra functional properties, such as electrical properties and timely behavior. However, at glance, a majority of the bugs listed in the errata relates functional behavior. Have a look yourself:

```
RTC: Register values invalid
CLOCK: Some registers are not reset when expected
I2S, New and inherited anomalies
I2S: RXPTRUPD and TXPTRUPD events asserted after STOP
...
```

With that said, the hardware is the easy part. Tools for chip design already include formal verification (model-checking), physics based electrical simulation, rigorous methods to testing etc. etc.

When it comes to firmware design.... typically nothing besides happy hacking until something eventually does not crash.

Earlier in the course we dug deeper into embedded Rust and the way we can leverage on the Rust language and ecosystem to build abstractions of the underlying hardware. In this way, a Rust based workflow facilitates firmware versioning and offers new opportunities to manage various chip steppings.

Here is where we should focus our effort.

This simple example showcase a path to the holy grail! Hardware software co-design, where we prove compliance of the firmware to the hardware specification. Ideally, both the hardware model (that we derived manually) and the implementation (that Nordic engineered) should both be automatically generated from a singe specification. That is the ultimate goal, where correctness by construction can become a reality.
