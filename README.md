# Language Debugging Checklist

A rigorous, language-agnostic **LLM Agent Skill** ([`SKILL.md`](SKILL.md)) structured into **Top-Down** and **Bottom-Up** verification tracks for auditing, debugging, hardening, benchmarking, and optimizing any programming language implementation—whether AOT-compiled, JIT-compiled, bytecode VM, or tree-walk interpreter—**applying the exact same rigor to the language's standard library** as to the compiler and runtime themselves.

## Two-Track Methodology

- **Part I — Top-Down Pipeline Validation (Source → Codegen, Increasing Depth):** Across a large and diverse set of tests and benchmarks, validates the lexer, parser/AST, resolver/type/static checker, IR generation, lowering, optimization passes (and structured fallback/remark telemetry), peephole optimization, and codegen in increasing levels of depth—outputting canonical textual debuginfo at each stage so the LLM directly validates every stage—alongside multi-LLM cross-review, zero-trust reachability, near-100% phase-change unit tests, numerics/fuzzing/concolic testing, `-O3 -g` DWARF5/PMU/syscall/PGO deep profiling, a dedicated **9-pattern unnecessary-copy & CoW elimination playbook** (opt-in copy telemetry + `perf script` caller attribution), and a catalog of **7 hard-won compiler/runtime failure classes** (global fast-path latch poisoning, unfolded constant ABI bridges, statement-vs-tail AST/IR structural splits, `-O0` vs `-O3` cold-stub/regalloc drift, hidden side-table RC races & spinlocks, redundant/inverted pass filters & trivial-CFG bloat, and bootstrap archive masking).
- **Part II — Bottom-Up Machine-Code, Safety, Runtime & C-Baseline Validation (Emitted Output → Root Cause):** Builds and runs a diverse idiomatic `gcc`/`clang -O3` C benchmark suite ported to the new language (verifying bit-identical output, compile time, stripped binary size, `1C`/`NC` runtime, peak RSS, and PMU counters), performs **both direct LLM disassembly audits and side-by-side disassembly comparisons against the established C compiler** on the same problems, executes a **9-class adversarial soundness & memory/runtime safety audit** (proving every safety mechanism—even in "safe-by-design" languages—and vetting every `unsafe`/FFI island against UAF, uninitialized reads, null/invalid dereferences, OOB/unowned reads, type confusion, unhandled exceptions, torn races, and `SIGSEGV`/`SIGBUS`/`SIGFPE`/`SIGILL`), enforces Valgrind `0/0` (with custom allocator hints) + guard pages across tests and benchmarks, and compares all backends side-by-side for exact feature completeness and identical cross-platform execution.
- **Part III — Scalability, Ecosystem Hardening & Release Certification:** Verifies concentric layer-by-layer $O(n \log n)$ algorithmic scaling (`1x -> 8x <= 9.5x`, innermost to outermost), concurrency & multi-core scaling (`1C -> 16C+`), LSP/MCP/REPL/packaging safety, equal-rigor standard library verification, and an 18-gate machine-verifiable certification scorecard.

## Six Pillars

1. **Complete** — every advertised feature, flag, pass, backend (compared side-by-side for exact cross-backend feature completeness), stdlib module, and tool is genuinely wired end-to-end from production entrypoints with zero silent stubs or dead code.
2. **Correct** — stage-by-stage textual debuginfo validation, near-100% unit test coverage spanning all corner cases and both sides of every behavioral phase change, sound static checking, exact numerics (`<= 0.5 ULP` `libm`, IEEE-754 specials, arbitrary-precision math, division/modulo/shift semantics), accurate error/exception unwinding, ABI compliance, and bit-identical differential parity across all backends and vs. C.
3. **Sound & Safe** — never trusts "safe-by-design" claims without proof; adversarially probes every implemented safety mechanism and vets every `unsafe`/FFI island across all 9 safety classes to eliminate use-after-free, double-free, use of uninitialized memory, null/wild/misaligned pointer dereferences, out-of-bounds or unintended/unowned memory reads/writes, type/tag confusion, unhandled exceptions, concurrent tearing, and hardware-trap `SIGSEGV`/`SIGBUS`/`SIGFPE`/`SIGILL`.
4. **Stable** — zero crashes, leaks, use-after-frees, or data races under Valgrind (with custom allocator hints), guard-page traps, sanitizers (ASan/UBSan/MSan/TSan), strict debug runtime guards, traditional/structured fuzzing, and concolic exploration.
5. **Scalable** — concentric layer-by-layer `O(n log n)` algorithmic complexity verified from innermost to outermost via `1x -> 8x` benchmark unit tests (`<= 9.5x` cap, so layers compose cleanly as `O((n log n) log(n log n)) ≈ O(n log n)`), plus race-free concurrency, deterministic parallel reductions, and linear multi-core speedup (`1C -> NC`).
6. **Performant** — competitive with idiomatic bare-metal `gcc`/`clang -O3` C across compile time, stripped binary size, runtime, peak RSS, and retired instructions, validated via direct LLM disassembly audits, side-by-side disassembly comparison vs. C, DWARF5 `-O3 -g` profiling, hardware PMU counting, and PGO.

## Installing & Using as an LLM Skill

Point your agent harness at [`SKILL.md`](SKILL.md) (or copy/symlink this repository into your agent's skills directory, e.g. `~/.gemini/skills/language-debugging-checklist/` or `.claude/skills/language-debugging-checklist/`):

```bash
git clone https://github.com/ZedPL/language-debugging-checklist.git
```

Then ask your LLM agent to execute the **full Top-Down + Bottom-Up certification audit** or a targeted phase against a forked checkout of your language repository. Every discovered bug is fixed in the user's fork and submitted as a small, focused GitHub PR—one per unique bug—with a corresponding Red-Then-Green unit test, forensic root-cause report, outstanding-issues notes, and the top attribution banner `(PR filed by <agent_name> on behalf of <user_name>)`.

## Contents

- **[`SKILL.md`](SKILL.md)** — The complete executable LLM skill: operating laws (applying equal rigor to the standard library and proving every safety mechanism), fork-and-PR workflow, Top-Down & Bottom-Up 12-phase audit and optimization protocol (including the 9-class adversarial soundness & safety matrix), subsystem corner-case matrices, disassembly/benchmark/profiling methodologies, and 18-gate certification scorecard.
- **[`LICENSE`](LICENSE)** — License terms.
