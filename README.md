# Language Debugging Checklist

A rigorous, language-agnostic **LLM Agent Skill** ([`SKILL.md`](SKILL.md)) for auditing, debugging, hardening, benchmarking, and optimizing any programming language implementation—whether AOT-compiled, JIT-compiled, bytecode VM, or tree-walk interpreter.

## Purpose

Language implementations routinely look "done" on paper while hiding unwired passes, stubbed features, silent ABI/numeric corruption, allocator leaks, quadratic compiler passes, and massive performance gaps versus bare-metal C. [`SKILL.md`](SKILL.md) codifies a zero-trust, evidence-driven engineering protocol distilled from full-stack compiler, runtime, stdlib, and tooling audits so an LLM (or human engineer) systematically proves a language implementation is:

1. **Complete** — every advertised feature, flag, pass, backend (compared side-by-side for exact cross-backend feature completeness), stdlib module, and tool is genuinely wired end-to-end from production entrypoints with zero silent stubs or dead code.
2. **Correct** — near-100% unit test coverage spanning all corner cases and both sides of every behavioral phase change, sound static checking, exact numerics (`<= 0.5 ULP` `libm`, IEEE-754 specials, arbitrary-precision math, division/modulo/shift semantics), accurate error/exception unwinding, ABI compliance, and bit-identical differential parity across all backends and target platforms.
3. **Stable** — zero crashes, leaks, use-after-frees, or data races under Valgrind (with custom allocator hints), sanitizers, strict debug runtime guards, traditional/structured fuzzing, and concolic exploration.
4. **Scalable** — concentric layer-by-layer `O(n log n)` algorithmic complexity verified from innermost to outermost via `1x -> 8x` benchmark unit tests (`<= 9.5x` cap, so layers compose cleanly as `O((n log n) log(n log n)) ≈ O(n log n)`), plus race-free concurrency, deterministic parallel reductions, and linear multi-core speedup (`1C -> NC`).
5. **Performant** — competitive with idiomatic bare-metal `gcc`/`clang -O3` C across compile time, stripped binary size, runtime, peak RSS, and retired instructions, validated via bottom-up disassembly comparison, DWARF5 `-O3 -g` profiling, hardware PMU counting, and PGO.

## Installing & Using as an LLM Skill

Point your agent harness at [`SKILL.md`](SKILL.md) (or copy/symlink this repository into your agent's skills directory, e.g. `~/.gemini/skills/language-debugging-checklist/` or `.claude/skills/language-debugging-checklist/`):

```bash
git clone https://github.com/ZedPL/language-debugging-checklist.git
```

Then ask your LLM agent to execute either the **full 12-phase certification audit** or a targeted phase (e.g., *Completeness Audit*, *Numerics Verification*, *Valgrind + Sanitizers Sweep*, *C-Baseline Benchmarks + Bottom-Up Disassembly*, or *DWARF5 + PMU + PGO Profiling*) against a forked checkout of your language repository. Every discovered bug is fixed in the user's fork and submitted as a small, focused GitHub PR—one per unique bug—with a corresponding Red-Then-Green unit test, forensic root-cause report, outstanding-issues notes, and the top attribution banner `(PR filed by <agent_name> on behalf of <user_name>)`.

## Contents

- **[`SKILL.md`](SKILL.md)** — The complete executable LLM skill: operating laws, 12-phase audit & optimization workflow, subsystem corner-case matrices, benchmark/profiling methodologies, and final release certification scorecard.
- **[`LICENSE`](LICENSE)** — License terms.
