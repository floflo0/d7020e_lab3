# Symbolic Execution

In this lab you will work with symbolic execution using the [symex](https://github.com/symex-rs/Symex) crate. The Symex project is work done by LTU students Ivar Jönsson, Erik Serrander and Joacim Norlen.

## Learning objectives

- General understanding of static symbolic execution:

  `Symex` is an example of a static symbolic execution framework. Static here implies that symex either covers all feasible paths or fails with an error (no approximation is done by the tool).

- General characteristics of low-level symbolic execution:

  Benefits of binary level analysis include:

  - Detailed analysis including generated code for function calls and stack handling.

  - Possibility to analysis of code including inline assembly and/or external legacy C/C++ code.

  - No need to blindly trust compiler backend (LLVM + linker) to be correct, as the analysis is done on the generated binary.

  Drawbacks of binary level analysis include:

  - Performance (analysis at binary level is more detailed at the cost of (typically) increased number of instructions to analyze)

  - An expression of instruction semantics in terms of bitvector operations (a translation unit) for each target ISA architecture is required (in this case the `armv7em`), whereas target agnostic analysis at LLVM-IR level covers all backends supported by LLVM.

- General understanding of execution time estimation by path analysis:

  Based on the vendors specification of the `armv7em` ISA the `symex` tool estimates the CPU time fore each path found (and thus the worst case execution time can be estimated).

  Overhead due to RAM/FLASH wait states and bus arbitration is currently not modelled in `symex`, however such extension can be developed.

Write a short reflection in your own words below, showing how you gained understanding towards the learning objectives/goals.

[Your reflection here]

Across the four exercises, I learned to use Symex to explore program paths,
check behavior, and compare implementations. It helped me find and fix bugs such
as integer overflow, estimate execution time to assess a system's
responsiveness, and model a device to check that our program interacts with it
correctly. Finally, I used Symex to compare implementations that have the same
behavior but different performance costs.

---

## Install

For Windows WSL please confer to [WSL.md](WSL.md).

`symex` is in early development and has not yet been released through `crates.io`. Instead you can install the tool directly from the git repo.

Symex is a symbolic execution engine building on the Bitwuzla SMT solver, which in turn builds on the Cadical SAT solver.

Bitwuzla and Cadical are not Rust projects, and must be built out-of-tree. For our use-case, the easiest option is to build Bitwuzla directly as a Symex dependency

Symex comes with the `build-bitwuzla` feature, which builds Bitwuzla as part of the Symex build. This allows us to avoid having a system-wide installation of Bitwuzla, however Cadical is still needed. On Linux, Cadical can typically be installed from your system package manager, e.g. on Arch

```shell
yay -S cadical
```

On MacOS, Homebrew is the recommended and supported way of sourcing Cadical

```shell
brew install cadical
```

It appears some other dependencies are needed, one of them is `meson`, you can also get it via e.g. Homebrew

```shell
brew install meson
```

Once you've installed Cadical, you can install Symex by running

```shell
cargo install --git https://github.com/symex-rs/Symex.git --features=build-bitwuzla,verbose-results
```

On MacOS, the Homebrew installation directory for Cadical is not on the default library search path, so you will need to add a Rust flag to tell the compiler where to find the Cadical library. By default using Homebrew, instead running

```shell
RUSTFLAGS='-L /opt/homebrew/lib' cargo install --git https://github.com/symex-rs/Symex.git --features=build-bitwuzla,verbose-results
```

should do the trick.


Alternatively, if you are interested in looking into the source code/and or play around with the examples in the repository, you may clone the repo and install the tool manually as follows:

- `cd` to some folder outside this repo.
- `git clone https://github.com/symex-rs/Symex.git`, and

- `cd symex`. Now you can install the `cargo-symex` cargo sub command.

- `cargo install --path cargo-symex --features=build-bitwuzla,verbose-results`

In this case you will also need Cadical, and the same Rust flags apply for MacOS.

If you already have a `cargo-symex` installed you can update an install by adding the `--force` flag to the install command.

### Rust version

Make sure you are on the latest Rust toolchain.

Add the `thumbv7em-none-eabi` compilation target.

```shell
rustup update
rustup target add thumbv7em-none-eabi
```

---

## Exercises

- `ex1`

  In this exercise you will get familiar with the `symex` tool. It is still fairly primitive but shows the principles of symbolic execution, which is the point here.

- `ex2`

  In this exercise we will look at a release build of the `ex1` program.

- `ex3`

  In this example we will see how we can model hardware, and verify that the user program accesses the hardware correctly.

- `ex4`

  Here you will prove functional equality by means of symbolic execution. You will also investigate the correlation between instructions executed by `symex` and instructions executed on bare metal hardware.

  Here you will also estimate worst case execution time (measured by clock cycles) and worst case stack usage.
