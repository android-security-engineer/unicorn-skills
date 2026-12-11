# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Unicorn Engine v2 — a lightweight, multi-architecture CPU emulator framework based on a
vendored fork of QEMU (in `qemu/`). The core is pure C exposing an architecture-neutral API
(`include/unicorn/unicorn.h`); language bindings live under `bindings/`.

## Build

Primary build system is CMake (there is also a legacy `make`-based path used by `samples/` and
`config.mk`, plus `build.rs`/`build.zig` for Rust/Zig consumers).

```bash
mkdir build; cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make            # or: nmake / ninja / msbuild depending on generator
```

See `docs/COMPILE.md` for MSVC, MinGW, MSYS2, Android NDK, and Linux→other cross-compiles.

Key CMake options (defined at the top of `CMakeLists.txt`):

- `UNICORN_ARCH` — semicolon-separated list of architectures to build. Default:
  `x86;arm;aarch64;riscv;mips;sparc;m68k;ppc;s390x;tricore`. **Trim this to speed up builds**
  when working on a single arch, e.g. `-DUNICORN_ARCH="x86"`.
- `BUILD_SHARED_LIBS` — shared vs static lib (default: shared when top-level project, static as subdir).
- `UNICORN_BUILD_TESTS` — build unit tests and samples (default ON when top-level).
- `UNICORN_FUZZ` — build OSS-Fuzz drivers.
- `UNICORN_LOGGING` — enable QEMU logging facility.
- `UNICORN_LEGACY_STATIC_ARCHIVE` — v1-style all-in-one `libunicorn.a`.

## Test

Unit tests are C files under `tests/unit/`, one per architecture (`test_arm.c`, `test_x86.c`, …)
plus cross-cutting suites (`test_mem.c`, `test_ctl.c`). They use the `acutest` framework
(`tests/unit/acutest.h`, wrapped by `unicorn_test.h`). Each file compiles to its own executable
named after the file and is registered with CTest.

```bash
# from the build directory (with UNICORN_BUILD_TESTS ON)
ctest                    # run all tests
ctest -R test_arm        # run one arch's suite
ctest --output-on-failure
./test_arm               # run a single test binary directly
```

Other test suites (`docs/Testing.md`): `tests/regress/` (Python + C, imported from v1),
`tests/rust-tests/`, `tests/fuzz/`, `tests/benchmarks/`. New tests should go in `unit/` first.

Rust binding: `cargo test` / `cargo build` (workspace root `Cargo.toml`, member
`bindings/rust/unicorn-engine`; `build.rs` builds the C library via CMake).

## Formatting

C code uses clang-format (LLVM base, 4-space indent, 80-col limit, Linux braces — see
`.clang-format`). Run `./format.sh` before committing C changes. Note it formats only the
top-level `*.c`/`*.h`, `msvc/`, `include/`, `tests/unit/`, `samples/`, and the
`unicorn*.c/.h` files inside `qemu/` — **not** the rest of the vendored QEMU tree.

## Architecture

### Core dispatch model

`uc.c` (~82KB) is the heart of the public API. `uc_open()` selects an architecture and sets
`uc->init_arch = uc_init_<arch>` (e.g. `uc_init_arm`, `uc_init_x86_64`, `uc_init_aarch64`).
The `uc_struct` (defined in `include/uc_priv.h`) is a large struct of **function pointers**
(`reg_read`, `reg_write`, `mem_map`, `gen_tb`, `set_tlb`, …) that each arch backend fills in.
This is how one architecture-neutral API dispatches to per-target QEMU code without runtime
type switching in the hot path.

- `include/unicorn/unicorn.h` — the public C API and all enums/error codes.
- `include/unicorn/<arch>.h` — per-arch register IDs and constants (source of truth for the
  binding constant generator).
- `include/uc_priv.h` — internal `uc_struct`, hook types, and the function-pointer typedefs.
- `uc.c`, `list.c` — API implementation and helpers.

### Vendored QEMU (`qemu/`)

A heavily modified QEMU fork. Per-architecture translation/CPU code lives in
`qemu/target/{arm,i386,m68k,mips,ppc,riscv,s390x,sparc,tricore}`. TCG (the JIT) is in
`qemu/tcg/` and `qemu/accel/tcg/`. Unicorn-specific glue files are named `unicorn*.c` /
`unicorn*.h` within the QEMU tree. `glib_compat/` provides a minimal glib replacement so the
fork doesn't depend on system glib.

Each architecture is compiled as a **separate object set** with target-specific preprocessor
defines and linked together into a single `libunicorn`. This is why `UNICORN_ARCH` directly
controls both build time and which `uc_init_*` symbols exist.

### Bindings (`bindings/`)

Bindings for Python, Rust, Java, Go, .NET, Ruby, Pascal, Haskell, VB6, Zig, and more. The
per-architecture constants exposed to every binding are **generated** from the C headers by
`bindings/const_generator.py` — when you add or change a constant in `include/unicorn/<arch>.h`,
regenerate rather than hand-editing the language-specific `*_const.*` files.

## Adding support for a new architecture / feature

1. Public constants → `include/unicorn/<arch>.h`, then regenerate bindings constants.
2. Backend implementation → `qemu/target/<arch>/` with a `uc_init_<arch>` that populates the
   `uc_struct` function pointers.
3. Wire the arch selection into `uc.c` (`uc_open` switch) and the `UNICORN_ARCH` list + build
   rules in `CMakeLists.txt`.
4. Add a `tests/unit/test_<arch>.c` and (optionally) a `samples/sample_<arch>.c`.

## PRs

Send pull requests against the `dev` branch (per README), not `master`. Add tests with every PR.
