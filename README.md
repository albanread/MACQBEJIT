# QBEJIT

**An in-process, W^X-compliant ARM64 JIT built on the [QBE](https://c9x.me/compile/)
optimizing compiler backend.** QBE IL goes in; executable machine code in
`mmap`'d memory comes out — no external assembler, no linker, no temporary
files, no subprocess. Available as a **Zig** runtime and as a standalone
**Rust** crate (`qbejit`), both driving the same vendored QBE-fork over FFI.

> Copyright (c) 2025–2026 Alban Read · MIT licensed · bundles QBE (MIT, ©
> Quentin Carbonneaux). See [License & attribution](#license--attribution).

---

## Table of contents

- [What this is](#what-this-is)
- [Why a JIT on top of QBE](#why-a-jit-on-top-of-qbe)
- [Use cases in compilers](#use-cases-in-compilers)
- [Repository layout](#repository-layout)
- [The Rust interface (`qbejit`)](#the-rust-interface-qbejit)
- [The Zig interface](#the-zig-interface)
- [Optimization & backend additions over stock QBE](#optimization--backend-additions-over-stock-qbe)
- [What is verified](#what-is-verified)
- [About QBE](#about-qbe)
- [License & attribution](#license--attribution)

---

## What this is

Two separate extractions live here, from two sibling repos by the same author
([github.com/albanread](https://github.com/albanread)):

- **[`jit/`](jit/)** — the real thing: an in-process, W^X-compliant ARM64 JIT
  built on top of QBE's optimizer, extracted from
  [FasterBASIC](https://github.com/albanread/FasterBASIC) (`zig_compiler/`).
  QBE IL goes in; executable machine code in `mmap`'d memory comes out — no
  assembler, no linker, no temp files, no subprocess.
- **[`aot/`](aot/)** — an earlier, ahead-of-time QBE integration from
  [FBCQBE](https://github.com/albanread/FBCQBE): QBE IL → assembly *text* →
  external `as`/`cc`. Kept for contrast; it is a batch text-to-text backend,
  not a JIT. See [`aot/README.md`](aot/README.md).

Neither is wired into a host build. Both exist to be read and evaluated. See
[REVIEW.md](REVIEW.md) for why `jit/` is the one that matters and for the full
investigation narrative.

**[`jit/rust/`](jit/rust/)** is a full Rust port of `jit/{c,zig}`, driving the
same vendored C QBE-fork over FFI instead of Zig — same architecture, one
language, one `cargo build`.

## Why a JIT on top of QBE

QBE gives you a small, fast SSA optimizer with a real register allocator and
instruction selector, in roughly 10k lines of readable C — a fraction of
LLVM's surface, with none of its build weight. What stock QBE does *not* give
you is an embeddable, in-process code generator: its `main()` reads `.ssa`
text and writes assembly *text*, which you then hand to `as` and `cc`. That
round-trip through the filesystem and external toolchain is fine for
ahead-of-time compilation and fatal for a JIT.

QBEJIT keeps QBE's entire parse → optimize → regalloc → isel pipeline and
replaces only the last mile: instead of emitting assembly text, it walks
QBE's *post-register-allocation* `Fn*` structures directly, flattens them into
a pointer-free C-ABI instruction array, and encodes ARM64 machine words into
`MAP_JIT` memory in-process. The result is a library you call from your own
process's entry point — no `main()`, no text in the hot loop, no subprocess.

## Use cases in compilers

QBEJIT is designed to be the **backend tier of a language runtime** — the
piece that turns your own IR into native code at runtime. Concretely:

- **Adaptive / tiered JITs.** Run a bytecode interpreter for cold code; when a
  method goes hot, lower it to QBE IL (or build it text-free, see below),
  compile it in-process, and install the native pointer. QBEJIT compiles one
  function per call, matching a tier's natural unit of recompilation — one hot
  method at a time.
- **REPLs and notebook kernels.** Compile and execute each entered expression
  or function with no temp files and no `cc` on the user's `PATH`. The whole
  round-trip is a library call.
- **Dynamic / managed-language runtimes.** The **patching layer** (below) is
  built specifically for this: moving-GC-safe object references (oop slots) and
  polymorphic inline caches (IC sites), both re-targetable at runtime without
  re-linking. This is what a Smalltalk/Ruby/JS-style runtime needs from its
  codegen backend and what a plain text-to-assembly backend cannot offer.
- **Embedded DSLs and query/expression compilers.** Compile a filter, a
  shader-like kernel, a numeric expression tree, or a database query plan to
  native code on demand — construct it with the text-free IR builder and never
  format a string.
- **Teaching and compiler research.** QBE's pipeline is small enough to read
  end to end; QBEJIT adds an equally small encoder/linker you can single-step,
  making the *entire* IR-to-executing-machine-code path legible in one sitting.

The trade-off is deliberate scope: **ARM64 / Apple Silicon only** on the JIT
path, and QBE's IL rather than a general SSA construction API. If you need
many targets or a giant instruction set, this is the wrong tool; if you need a
tiny, in-process, hackable native backend for one modern architecture, it is a
good fit.

## Repository layout

### `jit/` — the JIT

- **[`jit/c/`](jit/c/)** — QBE's SSA pipeline (parse → optimize → regalloc →
  isel), forked further than the `aot/` copy (adds NEON SIMD opcodes and more
  ARM64 peepholes — see [`design/QBE_extensions.md`](design/QBE_extensions.md)),
  plus the two files that make it an embeddable JIT rather than a `cc1`-alike:
  - `qbe_bridge.c/h` — replaces QBE's `main()` with a C API
    (`qbe_compile_il_jit(il_text, len, JitCollector*, target)`). No global
    `main()`; callable from another process's own entry point.
  - `jit_collect.c/h` — walks QBE's *post-register-allocation* `Fn*` (the same
    structures `emit.c` would otherwise turn into assembly text) and flattens
    it into a `JitInst[]`: fixed-size, pointer-free, C-ABI structs (register
    ids, opcode, immediates) readable directly from Zig or Rust, with zero text
    in the loop.
  - `ir_builder.{c,h}` — the **text-free** IR construction API. Build a QBE
    function directly with C calls (`newtmp`/`newcon`/`newblk` plus the
    `parsefn()` setup protocol), no `.ssa` string anywhere, feeding the
    identical optimizer pipeline.

- **[`jit/zig/`](jit/zig/)** — the ARM64 encoder and JIT runtime that consume
  `JitInst[]` (see [The Zig interface](#the-zig-interface)).

- **[`jit/rust/`](jit/rust/)** — the Rust port / evaluation crate `qbejit`
  (see [The Rust interface](#the-rust-interface-qbejit)).

- **`jit/reference/jit_stubs.zig`** — *reference only, not reusable*: a
  200+-entry `extern fn` jump table mapping QBE external-call names to
  FasterBASIC's own linked-in runtime. Shows the symbol-table pattern the
  trampoline island resolves against; tightly coupled to that runtime.

### `aot/` — the earlier ahead-of-time integration

See [`aot/README.md`](aot/README.md). Useful as a smaller, easier-to-read
reference for QBE's pipeline (`main.c` restored to QBE's plain upstream CLI
driver, `qbe -t <target> file.ssa`), and for the documented ARM64
register-allocator bug in `aot/known_issues/`.

### `design/` — design notes

- [`QBE_extensions.md`](design/QBE_extensions.md) — the backend modifications
  (summarized [below](#optimization--backend-additions-over-stock-qbe)).
- [`direct_qbe_ir_jit.md`](design/direct_qbe_ir_jit.md) — the text-free IR path.
- [`jit_design.md`](design/jit_design.md), [`jit_status_tracker.md`](design/jit_status_tracker.md),
  [`macjitbuffer.md`](design/macjitbuffer.md) — the JIT and W^X buffer design.

## The Rust interface (`qbejit`)

`jit/rust/` is an independent `cargo` package (own `Cargo.toml`) that drives
`jit/c/`'s vendored QBE-fork directly over FFI — no Zig toolchain involved at
all. `build.rs` compiles the vendored fork plus `ir_builder.c` and a small
`rust_bridge.c`, and `src/` mirrors the Zig modules one-to-one in safe Rust.

Two entry points converge on the same pipeline. **Text in:**

```rust
let collector = compile::compile_il_jit(
    "export function w $add(w %a, w %b) {\n@start\n\t%c =w add %a, %b\n\tret %c\n}\n",
    Some("arm64_apple"),
)?;
```

**Text-free** — construct the function directly, no `.ssa` string, no parser:

```rust
use qbejit::ir::{build_function_jit, op, Cls, FnSpec};

let collector = build_function_jit(
    FnSpec { name: "add", ret_cls: Some(Cls::W), is_export: true },
    Some("arm64_apple"),
    |f| {
        let a = f.par(Cls::W);
        let b = f.par(Cls::W);
        let start = f.new_block("start");
        f.set_current_block(start);
        let c = f.ins(op::ADD, Cls::W, a, b);
        f.ret(Some(Cls::W), c);
    },
)?;
```

Either way, the rest is the same four steps — encode, allocate `MAP_JIT`
memory, link/finalize, transmute to a function pointer and call:

```rust
let module = encode::encode(collector.instructions(), code_cap, data_cap);
let mut region = memory::JitMemoryRegion::allocate(code_cap, data_cap)?;
let (result, exec) = linker::link_and_finalize(&module, &mut region, runtime_ctx);
let f: extern "C" fn(i32, i32) -> i32 =
    unsafe { std::mem::transmute(region.get_function_ptr(offset)?) };
```

Key modules (all safe Rust over the FFI floor):

| Module | Role |
|---|---|
| `src/compile.rs` | safe text entry point; takes the process-wide lock, routes through the setjmp guard |
| `src/ir.rs` / `src/ir_ffi.rs` | text-free IR builder (`build_function_jit`) |
| `src/encoder.rs` | the `emit*` ARM64 instruction encoder (pure `u32`-returning fns) |
| `src/encode.rs` / `src/module.rs` | `JitInst[]` → `JitModule` (code/data + fixups) |
| `src/memory.rs` | `mmap`/`MAP_JIT`, `pthread_jit_write_protect_np` W^X toggling, icache flush |
| `src/linker.rs` | ADRP+ADD data relocations, external-call trampoline island, symbol resolution |
| `src/patch.rs` | **new** — moving-GC-safe oop slots + inline-cache re-patching |
| `csrc/rust_bridge.c` | the setjmp/longjmp protected-call wrapper so malformed IL can't `exit()` the host |

**Safety model.** QBE's parser calls `basic_exit()` on a fatal error;
`rust_bridge.c` establishes a setjmp scope (the same pattern `lua_pcall`
uses) so a malformed IL string returns `Err(ParseAborted)` instead of taking
the whole process down, and QBE's global state recovers for the next call.
`compile_il_jit` and `build_function_jit` share one process-wide lock (QBE's C
globals aren't thread-safe), so calls from different threads serialize
automatically.

See [`jit/rust/README.md`](jit/rust/README.md) for the module-by-module
provenance and [`jit/rust/FEATURES.md`](jit/rust/FEATURES.md) for a usage guide
(the IR builder's full instruction table, oop/IC patching how-to).

## The Zig interface

`jit/zig/` is the original ARM64 encoder and JIT runtime, `std`-only, consuming
the same `JitInst[]` the C side produces (read directly via `@cImport`):

- **`arm64_encoder.zig`** — standalone ARM64 instruction encoder, ~300 `emit*`
  functions returning raw `u32` words.
- **`jit_encode.zig`** — `JitInst[]` → `JitModule` (code/data buffers +
  unresolved fixups).
- **`jit_memory.zig`** — `mmap`/`MAP_JIT` allocation,
  `pthread_jit_write_protect_np` W^X toggling, icache invalidation.
- **`jit_linker.zig`** — resolves `ADRP`/`ADD` data relocations and builds the
  trampoline island for external calls.
- **`jit_capstone.zig`, `qbe.zig`** — Capstone disassembly and the top-level
  `compileILJit()` entry point.
- **`jit_runtime.zig`** — ties the above into `compileAndRun(il_text)`.

The Rust port is a straight transliteration of these five modules (encoder,
memory, encode, linker, runtime), so the two interfaces are architecturally
identical; the Rust side adds `ir.rs` (text-free builder) and `patch.rs`
(oop/IC patching), which have no Zig equivalent.

## Optimization & backend additions over stock QBE

The vendored QBE fork under `jit/c/` extends the upstream ARM64 backend for
high-performance codegen. Full detail in
[`design/QBE_extensions.md`](design/QBE_extensions.md); the summary:

### NEON SIMD extensions (ARM64)

Custom IL opcodes let a frontend emit vectorized loops directly:

| Opcode | Description | ARM64 |
|---|---|---|
| `neonldr` / `neonstr` | load / store 128-bit vector | `ldr/str qN, [addr]` |
| `neonldr2` / `neonstr2` | load / store 2 interleaved vectors | `ld2/st2 {vN.2d, vM.2d}` |
| `neonldr3` | load 3 vectors (for FMA) | optimized sequence |
| `neonadd` / `neonsub` / `neonmul` | vector float add / sub / multiply | `fadd/fsub/fmul vN.xs` |
| `neonaddv` | vector reduction (add) | `faddp` / `fadd` |

Arrangements `.4s`, `.2d`, plus `.8h` and `.16b` (added for Phase 3). Three top
NEON registers (`V28`–`V30`) are reserved as scratch for NEON macros (`NFPS`
adjusted in `arm64/targ.c` to exclude them).

### ARM64 instruction fusion & peepholes (`arm64/emit.c`)

- **Multiply-add fusion:** `T = A*B; R = T+C` → `madd R, A, B, C` (guarded by a
  `prev_result_used_later()` liveness check).
- **Compare-branch fusion:** `cmp R, 0; beq/bne L` → `cbz/cbnz R, L` — drops the
  `cmp` entirely.
- **Load/store pair (LDP/STP):** pairs adjacent `str`/`ldr` — notably the
  callee-save prologue/epilogue (~50% fewer memory instructions on entry/exit)
  and spill/reload sequences.
- **Indexed addressing:** `add R, base, idx; ldr v, [R]` →
  `ldr v, [base, idx]` — removes the address `add` and eases register pressure.

### Core modifications

- **`select` removed:** QBE's conditional-move instruction is replaced with
  explicit branch-based patterns in the fork, for consistent behaviour across
  complex types.
- **INT→DOUBLE precision fix:** conversion previously routed through 32-bit
  `float` (23-bit mantissa), losing data for integers > 16,777,216; now uses a
  direct `scvtf` to double precision.

### Runtime additions unique to the Rust port (not in the Zig original)

- **Moving-GC-safe oop slots** — object references route through a
  `data $__macvm_oop$name` slot instead of a code-embedded immediate, so a GC
  move is one bounds-checked 8-byte write to the always-writable data region:
  no W^X flip, no code patch, no icache flush. The already-executing function
  sees the new address on its next call.
- **Inline-cache (IC) site re-patching** — a call to a `$__macvm_ic$name`
  symbol is tracked by name and re-targetable at runtime (`repatch_ic_site`),
  handling the whole `make_writable → patch BL → make_executable` W^X sequence
  and falling back to a fresh trampoline stub when the new target is outside
  `BL`'s ±128 MB range.

## What is verified

The Zig encoder/memory/linker modules pass standalone (`zig test`) on this
machine (Darwin arm64, Zig 0.15.2): `arm64_encoder` 344/344, `jit_encode`
371/371, `jit_memory` 19/19 (including the W^X state machine), `jit_linker`
391/391 (chain-includes the three above).

The Rust crate's `cargo test`: **225 passing, zero warnings** (215 unit, 10
end-to-end) — both the QBE-IL-text path and the text-free path, each through
compile → encode → `mmap`/`MAP_JIT` allocate → link → execute, checking the
actual returned value of real generated code, plus the oop-slot and IC-site
patch mechanisms against live JIT'd code.

This is real end-to-end evidence that the pipeline is wired together
correctly — not a general bug-free guarantee. See
[`jit/rust/README.md`](jit/rust/README.md)'s "What's verified, and what's still
owed" and [REVIEW.md](REVIEW.md) for the precise open items (float/NEON
end-to-end paths, multi-function modules, the ARM64 register-allocation bug
investigation).

## About QBE

[QBE](https://c9x.me/compile/) is a compact, portable optimizing compiler
backend by **Quentin Carbonneaux** (`quentin@c9x.me`). It offers most of the
performance of advanced compilers in roughly 10% of the code, exposing a small
SSA intermediate language and a full optimize → register-allocate → instruction-
select pipeline for AMD64, ARM64 and RISC-V. It is free software under the MIT
license; the canonical repository is <https://git.sr.ht/~mpu/qbe>.

QBEJIT vendors a fork of QBE's sources (under `jit/c/` and `aot/core/`) and
builds on that pipeline. All credit for the underlying optimizer, register
allocator and instruction selector belongs to QBE and its author.

## License & attribution

QBEJIT is **MIT licensed**, **Copyright (c) 2025–2026 Alban Read**. The MIT
license is fully compatible with QBE's own MIT license, so this combined work
can be — and is — distributed under MIT, provided **both** copyright notices
are retained:

| File | Covers | Copyright |
|---|---|---|
| [`LICENSE`](LICENSE) | the QBEJIT extraction, Zig runtime, Rust port, IR builder, patching layer, backend extensions, docs | (c) 2025–2026 Alban Read (MIT) |
| [`LICENSE-FBCQBE`](LICENSE-FBCQBE) | code derived from the FasterBASIC / FBCQBE source repos | (c) 2025–2026 Alban Read (MIT) |
| [`LICENSE-QBE`](LICENSE-QBE) | the vendored QBE backend under `jit/c/` and `aot/core/` | (c) 2015–2026 Quentin Carbonneaux (MIT) |

In short: **Alban Read's own contributions** (everything that makes this a JIT
— the encoder, memory manager, linker, IR builder, patching layer, the NEON /
peephole backend extensions, and all documentation) are `(c) Alban Read`, MIT.
**QBE's pipeline** remains `(c) Quentin Carbonneaux`, MIT, as required by its
license. A redistribution must ship both notices; the two MIT grants impose no
further, conflicting conditions.
