---
name: language-debugging-checklist
description: Rigorous, language-agnostic top-down and bottom-up engineering checklist and execution protocol for auditing, debugging, hardening, benchmarking, and optimizing any programming language implementation (AOT compiler, JIT, bytecode VM, or interpreter) and its standard library so it is provably complete, correct, sound and memory-safe, stable, scalable, and performant relative to idiomatic bare-metal C. Use whenever building, auditing, debugging, probing memory/type/runtime safety and soundness, dumping/validating compiler stages, disassembling and comparing against C, fuzzing, memory-checking, benchmarking, profiling, or preparing a programming language compiler, interpreter, runtime, standard library, or toolchain for release.
---

# Language Implementation Verification, Debugging & Optimization Skill

This skill defines a **zero-trust, evidence-driven, two-track (Top-Down + Bottom-Up) protocol** for proving that a programming language implementation (compiler, interpreter, JIT, runtime, standard library, and developer tooling) meets production engineering standards across **six non-negotiable pillars**:

1. **Completeness** — Does *everything* it is supposed to do (zero unwired dead passes, zero silent stubs, zero toy fallbacks, zero fake CLI/LSP/MCP/stdlib/target claims, exact cross-backend parity).
2. **Correctness** — Does *nothing* it is not supposed to do (sound static analyses, exact integer/floating-point/library numerics, sound error/exception unwinding, ABI compliance, bit-identical differential parity across backends and vs. C).
3. **Soundness & Safety** — Proves that **every safety guarantee the language claims is actually enforced**, and **every unsafe surface is tightly bounded and vetted**: zero use-after-free, double-free, use of uninitialized memory, null/wild/misaligned pointer dereference, out-of-bounds reads/writes or unintended/unowned memory access, type confusion, unhandled exceptions, torn concurrent accesses, or hardware-trap `SIGSEGV`/`SIGBUS`/`SIGFPE`/`SIGILL` crashes—verified adversarially even on "safe-by-design" languages.
4. **Stability** — Never crashes, leaks, races, deadlocks, or errors when it shouldn't (Valgrind `0/0` with custom allocator client-request hints, sanitizers, strict debug runtime guards, guard pages, traditional/structured/concolic fuzzing).
5. **Scalability** — Concentric layer-by-layer $O(n \log n)$ algorithmic scaling (`1x -> 8x <= 9.5x`) from innermost to outermost layers, plus race-free concurrency, deterministic reductions, and strong physical-core speedup (`1C -> 16C+`) when parallel.
6. **Performance** — Competitive with idiomatic bare-metal `gcc`/`clang -O3` C across compile time, compiled stripped binary size, single- and multi-core runtime, peak RSS, and hardware retired instructions—verified **top-down** (textual debuginfo stage dumps, DWARF5 `-O3 -g`, PMU, syscall/heap profiling, PGO) and **bottom-up** (direct LLM disassembly audit + side-by-side hot-loop disassembly comparison vs. an established C compiler).

Apply these rules ruthlessly. Treat **every** claim—whether in a README, spec, comment, prior audit, AI summary, or passing unit test—as **unverified until proved by tracing live execution from production entrypoints and running executable checks**.

---

## Two-Track Architecture: Top-Down vs. Bottom-Up Validation

Across a **large and diverse corpus of tests and benchmarks**, attack the language implementation from **both directions** so they meet cleanly in the middle:

- **Part I — Top-Down Validation (Source → Machine Code, Increasing Levels of Depth):**
  Start at the source text and descend stage by stage—**lexer → parser/AST → name resolution & type/static checking → IR generation → lowering → optimization passes → peephole optimization → machine IR / register allocation → codegen**—ideally outputting each stage in a **canonical textual debuginfo representation** so an LLM directly inspects and validates every stage's output before moving deeper, reinforced by multi-LLM cross-review, reachability audits, near-100% phase-change unit tests, numerics/fuzzing/concolic verification, and top-down `-O3 -g` DWARF5/PMU/syscall/PGO profiling.
- **Part II — Bottom-Up Validation (Emitted Binary / Runtime → Root Cause):**
  Start from the actual compiled executables, object files, and running processes:
  1. Run a broad **C-baseline benchmark suite** verifying bit-identical outputs, compile time, stripped binary size, runtime, RSS, and hardware PMU counters.
  2. **Disassemble emitted binaries** and perform BOTH **direct LLM correctness/quality audits** of the emitted instructions AND **side-by-side disassembly comparisons** against an established C compiler (`gcc`/`clang -O3`) solving the exact same problem—tracing every extra instruction, spill, check, or missed vectorization back to its responsible top-down pass.
  3. Validate live memory safety with **Valgrind allocator hints (`0/0`)** & strict debug runtimes, and execute every cross-compiled backend on its real target/emulator to prove feature completeness and identical cross-platform behavior.
- **Part III — Scalability, Tooling & Release Certification:**
  Certify concentric-layer $O(n \log n)$ scaling (`1x -> 8x <= 9.5x`), concurrency/multi-core scaling, interactive LSP/MCP/REPL/packaging hygiene, and sign off every machine-verifiable release gate.

---

## 0. Core Operating Laws (Anti-Self-Deception Rules)

Violating any law in Section 0 invalidates audit results. Enforce all twelve unconditionally:

1. **Zero-Trust Reachability From Production `main()`:**
   Code that exists in the repository and passes its own isolated unit tests **does not exist** unless it is transitively reachable from a real production entrypoint (`compiler`, `interpreter`, `repl`, `lsp`, `mcp`, `packager`, `playground`) and executes on real user inputs.
2. **Mandatory Red-Then-Green (RTG) Regression Test for Every Bug:**
   Whenever any bug or issue is found, write a new focused automated unit test that is first observed **RED** (failing for the exact root cause before the fix) and then observed **GREEN** (passing after the fix). Never mark a bug fixed or file a PR without witnessing the RED failure first and including that test alongside the fix.
3. **Negative Controls Prove Every Check Can Fail:**
   Every static check, type/contract/capability verifier, runtime sanitizer, Valgrind check, tree-shake audit, and performance/complexity scaling gate MUST have a negative control input that provably triggers a failure/rejection. A gate that always passes is broken.
4. **Anti-Shadow-Test Rule:**
   Tests for a compiler pass, runtime routine, or stdlib module MUST import and execute the real production code—never a test-local reimplementation of the algorithm. Mechanically reject test files with zero imports from or zero coverage hits in their target production module.
5. **Fail-Closed Everything:**
   Unknown static-analysis states, unparsable inputs, unreadable caches, missing files, ambiguous symbols, unsupported targets, rejected optimizer transformations, and unproved verification obligations MUST **fail closed** (error or conservative slow path)—never silently return "OK", synthesize empty results, fall back to a wrong ABI, or forge verification counts.
6. **Bind Verification to the Exact Emitted Artifact:**
   A verification report, proof certificate, or coverage summary MUST attest to the exact IR/object/binary bytes emitted—never to a different optimization mode, a separately re-parsed source, or a hardcoded success struct.
7. **Independent Evidence Verification:**
   When consuming audit findings from other LLMs, humans, or static analyzers, **never take any claim at face value**. Independently read the cited `file:line`, trace live callers, write a minimal reproduction, and classify each finding as `CONFIRMED`, `PARTIAL`, or `FALSE POSITIVE` before patching.
8. **No Hidden Allowlists Masking Dead/Leaked Code:**
   Fix reachability, tree-shaking, and static analysis architecturally (e.g., partial evaluation + call-graph reachability from `main()` conditioned on target OS/arch) rather than piling up brittle exception allowlists.
9. **Spec, Implementation, Tooling & Docs in Lockstep:**
   Every syntax, semantic, ABI, or CLI change MUST update the language spec, parser/checker/codegen, formatter, LSP/syntax highlighter, AI/MCP authoring prompts, tests, and user documentation in the same wave.
10. **Fork-Based, One-Bug-Per-PR Remediation & Forensic Reporting:**
    Fix every discovered bug on a dedicated branch in the **user's own forked checkout** of the compiler's (or standard library's) source tree, and file a **small, focused GitHub PR—strictly one PR per unique bug found**—containing the fix, its corresponding red-then-green unit test, a detailed forensic analysis, explicit disclosure of any outstanding uncovered issues, and the top attribution banner `(PR filed by <agent_name> on behalf of <user_name>)`.
11. **Equal Rigor for the Standard Library:**
    **Every single rule, phase, and certification gate in this skill applies with the exact same rigor to the language's standard library (and bundled prelude/runtime libraries) as to the compiler or interpreter itself.** Do NOT treat standard library code as second-class: audit every stdlib package line-by-line via multi-vendor cross-review, ban silent stubs and in-memory I/O/crypto/protocol mocks, require near-100% corner-case and phase-change unit test coverage, adversarially probe every safety invariant and unsafe/FFI wrapper, verify numerical/ULP accuracy against external oracles, fuzz and concolically test parsers/codecs/collections, run Valgrind (`0/0`) and sanitizers across stdlib suites, certify concentric-layer $O(n \log n)$ (`1x -> 8x <= 9.5x`) scaling, compare stdlib performance and hot-loop disassembly side-by-side against idiomatic C (`gcc`/`clang -O3`), and fix every stdlib bug via its own focused fork PR with a Red-Then-Green test.
12. **Never Trust "Safe-by-Design" Claims — Prove Every Safety Mechanism & Vet Every Unsafe Surface:**
    Whether a language claims to be memory-safe/type-safe by design OR exposes explicit unsafe/manual memory features, **safety is NEVER taken on faith**. A "safe" language is only as safe as the actual implementation of its borrow/ownership checker, RC/GC insertion & elision, bounds-check elimination, exhaustiveness/null checker, exception unwinder, optimizer passes, runtime allocator, and stdlib/FFI wrappers—a single compiler or runtime bug turns 100% "safe" user code into silent use-after-free, uninitialized reads, out-of-bounds memory access, type confusion, or `SIGSEGV`. Actively try to **break** every safety mechanism with adversarial corner-case exploit tests, AND inventory and rigorously vet every unsafe escape hatch, raw pointer op, FFI boundary, and inline machine-code blob across the compiler, runtime, and standard library.

### 0.1 Fork-and-PR Bugfix Submission Workflow (One PR per Unique Bug)
For **every** unique bug or issue discovered during any phase of this checklist:
1. **Branch Cleanly in the User's Fork:** Create a clean, narrowly scoped feature branch off the latest upstream default branch inside the **user's own forked checkout** of the compiler's source tree (e.g., `fix/<subsystem>-<short-bug-slug>`). Never bundle multiple unrelated bugs into a mega-PR.
2. **Write & Run the RED Test First:** Add a dedicated unit test targeting the exact root cause and execute it on the unpatched tree to confirm it fails (**RED**) for the exact expected reason. Record the exact command and failure output.
3. **Implement the Minimal, Root-Cause Fix:** Fix the underlying bug cleanly (no band-aids or hidden allowlists), run the new unit test to confirm it passes (**GREEN**), and run the surrounding test suite, Valgrind/sanitizers, and lint/format checks to verify zero regressions.
4. **Push to the User's Fork & File a Focused GitHub PR:** Push the branch to the user's fork and open a GitHub Pull Request containing ONLY that unique bug's fix and its red-then-green unit test. Format the PR body using this exact structure:
   ```markdown
   (PR filed by <agent_name> on behalf of <user_name>)

   ## Forensic Analysis
   - **Location:** `path/to/file:line`
   - **Root Cause:** Precise technical explanation of why the bug occurs and how it is reached from production entrypoints.
   - **Minimal Reproducer & Observed Failure (RED):** Exact input/command and failure output observed before the fix.

   ## Fix
   - Exact description of the code change and why it resolves the root cause cleanly across edge cases / phase-change boundaries.

   ## Red-Then-Green Unit Test & Verification
   - **New Test:** `path/to/test_file` (confirmed RED before fix -> GREEN after fix).
   - **Verification Commands Run:** Tests, Valgrind/sanitizers, formatter/linter, and differential checks executed.

   ## Outstanding Issues / Scope Limitations
   - Explicitly list any related edge cases, secondary backends, architectural limitations, or follow-up work that this focused PR intentionally does NOT cover (or state `None identified` if verified closed across all backends/callers).
   ```

---

# PART I — TOP-DOWN VALIDATION (SOURCE → CODEGEN, INCREASING DEPTH)

Top-down validation starts from source programs and walks down every architectural layer of the compiler/interpreter in strictly increasing levels of depth—verifying completeness, static soundness, stage-by-stage textual debuginfo outputs, numerical exactness, fuzzing/concolic resilience, and top-down compiler/benchmark profiles.

---

## 1. Phase 1 — Multi-Vendor Line-by-Line Critical Cross-Review

Single-model or single-author reviews develop blind spots and rationalize their own shortcuts. Run structured adversarial code review across **multiple independent LLMs** (preferring distinct model vendors/families, or isolated fresh non-editing instances when only one vendor is available):

### Protocol
1. **Partition the Entire Stack into Auditable Slices:**
   Divide the codebase cleanly so every production file is actually read line-by-line (not skimmed by grep alone):
   - Frontend: lexer, parser, macro/desugar, name resolution, module loader, incremental cache.
   - Static Analysis: type inference/checker, exhaustiveness, ownership/lifetime/borrowing, effects/capabilities/taint/units/contracts/SMT.
   - Middle-End: IR lowering, IR verifier, every optimization pass, partial evaluator, auto-parallelizer.
   - Backends & Linkers: instruction selection, register allocation, machine peepholes, ABI lowering, object/container emission, linker, cross-target codegen.
   - Runtime & Memory Management: allocator/slab/arena/GC/RC, concurrency/scheduler/TLS, BigInt & numerics, `libm`, collections, FFI, OS/IO/network/crypto wrappers.
   - Tooling & Distribution: CLI driver, REPL/interpreter/JIT, LSP, MCP, debugger/DWARF, formatter, doc generator, packagers, installers, CI/release workflows, browser/WASM playground.
2. **Dispatch Independent Reviewers in Parallel:**
   Instruct each reviewer to:
   - Cite exact `file:line` and concrete triggering inputs (counterexamples) for every issue.
   - Classify severity (`P0` memory corruption/wrong answer/forged verification/broken build; `P1` broken supported feature/wrong diagnostic/major perf cliff; `P2` edge case/minor inefficiency; `P3` editorial).
   - Actively hunt for **silent stubs, unwired passes, optimistic-default analyses, ABI mismatches, unchecked overflows, RC/GC leaks, and test theater**.
   - Avoid editing code during review; produce a structured report.
3. **Adjudicate & Verify Every Finding Independently:**
   - Reproduce each P0/P1 claim against the live compiler/runtime (or trace the live call graph from `main()`).
   - Fix each confirmed unique defect on a clean branch in the user's fork via a focused PR with a Red-Then-Green unit test (§0.1).
4. **Cross-Pollinate & Iterate Until Convergence:**
   - In Round `N+1`, share the fixes and open issues from Round `N` with all independent reviewers so each model can attack both the new fixes and the other reviewers' blind spots.
   - Stop only when all reviewers pass the work and the set of confirmed open P0/P1 issues converges to zero.

---

## 2. Phase 2 — Deep Zero-Trust Completeness Audit ("Zero Stubs, Zero Dead Passes")

The #1 failure mode of ambitious language projects—especially LLM-assisted ones—is **building real subsystems that are never wired into the live pipeline** or **shipping stubs disguised as working features**. Audit completeness systematically:

### 2.1 Transitive Reachability Census From Every Production `main()`
- Build or trace the **actual module/symbol dependency graph** starting strictly from each shipped binary's `main()` (compiler, cross-compiler, interpreter/REPL, shell, LSP, MCP, playground WASM).
- Compute per-subsystem metrics:
  `Total non-test source files` vs. `Reachable & executed at runtime` vs. `Dead / orphaned`.
- Investigate **every** orphaned subsystem, optimizer pass, static check, backend, linker, and runtime helper:
  - Either **wire it live** (with end-to-end tests proving execution) OR **delete/quarantine it** and fail closed cleanly if unimplemented. Never let dead code inflate feature claims.

### 2.2 CLI, Flag & Subcommand Honesty Audit
Check every flag and subcommand listed in `--help`, CLI parser tables, and documentation:
- Does every declared subcommand (`build`, `run`, `check`, `test`, `fmt`, `doc`, `bench`, `cover`, `clean`, `lsp`, `mcp`, `explain`, `profile`, `query`, `cache`, etc.) actually execute real logic instead of printing `"unimplemented"` or silently exiting `0`?
- Does every flag (`--opt`, `--no-cache`, `--target`, `--emit`, `--debug`, `--strip`, `--deny-warnings`, `--verified-only`, `--format`, `-j/--jobs`, etc.) actually take effect?
  - *Classic traps to check:* `--no-cache` accidentally bypassing middle-end optimizer passes; `--deny-warnings` or `--verified-only` stripped by a wrapper; `--format` rejected by a secondary router; cache GC reporting evictions without persisting deletions; verification flags hardcoding `verified: true` or `certs: fn_count` without running a verifier!

### 2.3 Language Feature & Stdlib End-to-End Wiring Matrix
For **every** advertised language construct, annotation, attribute, syntax form, target, and stdlib module, verify the full vertical slice (`Parser -> Resolver -> Checker -> Lowering -> Optimizer -> Codegen -> Runtime -> Linker -> Execution`):
- **Ban Wildcard Fallback Dispatch & Shadow-Dispatcher Tests:** Audit every internal AST, IR, bytecode, and lowering-frame dispatcher to ban catch-all wildcard arms (`_ -> ...`) that silently route new variants into the wrong handler (requiring exhaustive matches so adding a variant forces a compile error at every missing dispatch site). Test **every** syntax form and attribute end-to-end through the **shipped CLI compiler binary**—never rely solely on unit tests that instantiate their own private copy of an internal dispatcher!
- **Entrypoint (`main`) Return & Exit-Code Contract:** Test `main()` across ALL valid and invalid return types (`int`, `unit`, `T | #error`, `String`, `float`, `bool`, tuples, out-of-range integers) plus CLI-attribute/flag-parsing entrypoints—proving unsupported return types fail closed at compile time and valid error-union/status returns produce exact exit codes.
- Check that syntax parsed in the **live** parser (not an obsolete copy!) actually reaches lowering and emits real code/runtime calls.
- Check that annotations/attributes (CLI parsers, contracts, inline/in-place/const-time/pure/taint/units/packed/alignment/FFI) are **actually checked and lowered**, not silently parsed and discarded.
- Check that specialized targets (cross-OS/arch, Wasm standalone vs. WASI, GPU PTX/SPIR-V, MCU bare-metal, FPGA/HDL) run the **real compiler frontend/IR**, not a toy regex scanner, single-expression parser, or dummy constant-returning emitter.
- Check that dynamic libraries, plugins, and standard library packages actually compile real language source—not empty stubs, hand-coded hex placeholders, `awk`-scraped metadata missing multi-line declarations, or hidden C/Node shims violating toolchain guarantees.
- Check stdlib modules for **in-memory mocks masquerading as real I/O**:
  - Do `fs`/`net`/`proc`/`timer`/`signal`/`random`/`pmu` invoke real OS syscalls/APIs?
  - Does `proc.run` honor `env`, `cwd`, `timeout`, and stdio pipes instead of ignoring them while reporting `applied: true`?
  - Does TLS/crypto use real vetted AEAD/X.509/CSPRNG primitives instead of custom XOR/HMAC-CTR placeholders or deterministic nonces/transaction IDs?

### 2.4 Semantic Hollow-Pass, Synthetic-Witness & Unwired-Infrastructure Audit
Keyword grep (`TODO`, `FIXME`, `stub`, `unimplemented`, `placeholder`) **will NEVER catch semantic hollow passes**—hundreds of lines of cleanly formatted, unit-tested code that compile and pass without any stub markers yet perform zero real work on real programs. Explicitly audit every pass, verifier, analysis, and cost model for these four silent failure modes:
- **Synthetic / Reflexive Witnesses Masquerading as Verification or Optimization:** Inspect every compiler pass or verifier that emits a proof, certificate, cost bound, or optimization report. Verify it lowers and inspects the **actual input IR/CFG/expressions** rather than synthesizing a trivial 1-node reflexive dummy witness (`lhs == rhs`, `merges == 0`, hardcoded `verified: true` / `ok`) and feeding that dummy witness to a real checker! Require a **behavioral mutation test** for every optimization and verification pass: feed a non-trivial input that MUST trigger at least one real rewrite/elimination (or fail verification when corrupted) and assert `rewrites > 0` / transformed IR differs / corrupted input is rejected.
- **Unit-Tested Infrastructure Never Threaded Into the Live Pipeline:** Do not stop at module-level reachability (`import` exists)—verify **call-site & dataflow wiring** inside the live pipeline! Classic failure modes include an analysis cache, dominator tree, alias/escape analyzer, or e-graph engine that has 100% passing standalone unit tests yet is never passed through the main optimization driver (leaving every pass to recompute analyses from scratch or bypass the engine completely).
- **Silent Target / Enum Fallthroughs to Wrong Defaults:** Audit every target-architecture, ABI, scheduler, cost-model, and calling-convention dispatch switch to confirm adding a new architecture or backend never falls through a default/not-found arm to an unrelated target's model (e.g., an ISA silently inheriting a stack-VM or different-ISA latency/register model). Assert explicit exhaustive matching or fail-closed errors on unknown targets.
- **Zero Silent Return-0 / `-ENOSYS` Platform Stubs in Build Scripts & Object Generators:** Do not audit only high-level source files—audit every **machine-code stub generator, linker glue emitter, object writer, and build script** for non-primary OS/ISA targets (macOS, Windows, ARM64, RISC-V, Wasm) that silently emit `return 0` / `return -ENOSYS` placeholders for critical runtime hooks (stack-overflow guard-page/altstack/VEH handlers, dynamic library loading, OS thread creation, sockets, CSPRNG, clocks, directory iteration, TTY, subprocess execution). Such hidden object-level stubs pass primary-OS tests 100% cleanly while turning secondary OSes into raw `SIGSEGV`/unhandled-exception crashes or broken I/O!
- **Enforce `-z defs` (`--no-undefined`) & Disable Host-Private Inline Fastpaths on Freestanding Plugins:** Always link freestanding shared-library plugins with `-z defs` / `--no-undefined` so an inline runtime fastpath (such as an inline allocator bump sequence calling a host-only TLS/state symbol) can never silently emit an unresolved PLT/GOT relocation that fails at `dlopen` time or breaks Mach-O/PE linking on secondary OSes. Disable host-state inline fastpaths when compiling freestanding plugin objects that must route allocations through an injected host runtime context.
- **Cross-Subsystem Duplicate Allowlists & Registry Drift:** Whenever a static gate, evaluator, parser, or codegen pass maintains an explicit allowlist of valid syntax qualifiers, intrinsics, built-in types, or target facets, maintain **one canonical source of truth** (or an automated lockstep parity test) so tightening validation in one engine cannot silently reject documented/playground/stdlib forms supported by another!
  - Do database/storage/wire-format libraries (SQLite, WAL, Parquet, Arrow, Protobuf, HTTP) actually persist to disk / conform to wire specs instead of mutating in-memory arrays or emitting proprietary lookalike bytes?
- **Persistent Storage & Cross-Process Crash-Consistency Tests:** Test every persistent store, cache, or serializer across **two separate OS processes** (write in Process A, exit completely, read back in fresh Process B) with every value kind (especially heap-allocated BigInts, strings, nested structs, and collections)—in-process round-trips never catch serialized process-local handles or raw pointers! Also test **corrupt, truncated, and unreadable files** (must fail closed and NEVER silently overwrite existing user data!) and **read-only / failing commits** (must surface an explicit write-failure error, NEVER silently report success!).
- Check browser/WASM playgrounds: inspect binary strings (`strings playground.wasm`) to ensure it is NOT a frozen stale binary from an older compiler or a lookup table returning canned outputs for preset examples!

### 2.4 Real Coverage Gate: Near-100% Coverage, Corner Cases & Phase-Change Boundaries (Anti-Theater)
- Run workspace-wide consolidated **line, branch, region, and function coverage** across **all** production files (excluding tests).
- **Near-100% Coverage Requirement:** Drive unit test coverage **as close to `100%` as is reasonable** on every production file (treating `>= 95%` per-file lines/functions/regions as a bare minimum floor, only leaving truly unreachable defensive traps uncovered with explicit justification) with **zero ignored/skipped tests** hiding failures.
- **Beyond Line Coverage — Corner Cases & Both Sides of Every Behavioral "Phase Change":**
  Line coverage alone is insufficient—100% of lines can execute while missing critical boundary bugs. Every unit test suite MUST explicitly exercise:
  - **All corner cases** for the unit's domain (empty `0`, singleton `1`, max/min limits, duplicates, self-aliasing, invalid/malformed inputs, error/unwind paths, non-ASCII/UTF-8 edge cases).
  - **Inputs strictly on BOTH sides of every behavioral "phase change" (threshold / regime transition)**—always testing at least `threshold - 1`, `threshold`, and `threshold + 1`:
    - *Numeric / representation transitions:* signed/unsigned/width boundaries (`2^31-1` / `2^31`, `2^62-1` / `2^62`, `2^63-1` / `2^63`), primitive-to-BigInt promotion & demotion, BigInt schoolbook-to-Karatsuba limb thresholds, subnormal-to-normal floats, Payne-Hanek trig range-reduction cutoffs.
    - *Memory / container transitions:* small-string / inline-buffer vs. heap spill, slab size-class boundaries, `RC == 1` in-place mutation vs. `RC > 1` COW clone, flat contiguous array vs. persistent tree / radix-trie transition, hash-table load-factor resize/rehash trigger, stack-frame probe (`4 KiB`) boundary, cache hit vs. LRU eviction boundary.
    - *Compiler / optimizer / runtime transitions:* scalar loop vs. SIMD vectorized loop + uneven tail (`N = W-1, W, W+1`), inlining / unrolling / partial-evaluation size budgets, serial vs. auto-parallelized loop trip-count cutoffs, small-switch branch chain vs. jump-table/LUT threshold, register-allocated vs. spill-to-stack pressure boundary, single-byte ASCII vs. 2/3/4-byte UTF-8 fast/slow paths.
- Mechanically verify that every test file imports and executes its target production package (anti-shadow-test rule).

---

## 3. Phase 3 — Top-Down Stage-by-Stage Pipeline Validation (Textual Debuginfo Dumps & Corner-Case Matrix)

Across a **large and diverse suite of unit tests and benchmark programs**, validate the entire compiler pipeline **from top to bottom in increasing levels of depth**.

### 3.1 Textual Debuginfo Stage-Dump Protocol (Increasing Depth)
Ensure the compiler can emit a **clean, deterministic, human- and LLM-readable textual debuginfo dump** (carrying source spans, inferred types, ABI/calling-convention tags, ownership/RC annotations, proof facts, and pass names) at **every** stage of compilation (`--dump-tokens`, `--dump-ast`, `--dump-typed-ast`, `--dump-ir`, `--dump-lowered-ir`, `--dump-ir-after=<pass>`, `--dump-peephole`, `--dump-mir`, `--dump-asm`, `--opt-notes`). Walk through all **8 depths in strict order**, having the LLM validate each stage's textual output before descending to the next:

1. **Depth 1 — Lexer & Token Stream (`--dump-tokens`):**
   Validate token kinds, exact byte/line/col spans, escaped string/char payloads, numeric literal widths/radices, trivia/comment boundaries, UTF-8 validity, and error recovery tokens.
2. **Depth 2 — Parser & AST (`--dump-ast`):**
   Validate operator precedence/associativity, statement vs. expression boundaries, desugarings, attribute attachment, pattern trees, spans, and recovery on malformed inputs.
3. **Depth 3 — Name Resolution, Typed AST & Static Proof Facts (`--dump-typed-ast` / `--dump-facts`):**
   Validate canonical module-qualified symbol resolution (zero bare-name collisions), inferred types, generic instantiations, overload selection, coercions, exhaustiveness verdicts, and attached static facts (intervals/ranges, bounds proofs, taint, units, capabilities, linearity, contracts, constant-time annotations).
4. **Depth 4 — High-Level / Canonical IR Generation (`--dump-ir`):**
   Validate well-formed SSA / CFG / RVSDG structure, exact phi arities & block domination, short-circuit evaluation order, exception/error unwind edges, closure capture lifting, LIFO cleanup insertion, and ownership/RC annotations (verified by mandatory IR & ownership verifiers).
5. **Depth 5 — Lowering (`--dump-lowered-ir`):**
   Validate smallest-primitive integer carrier selection, struct/union/enum memory layouts & niche packing, scalarized vs. boxed calling-convention lowering, checked-arithmetic / BigInt slow-path lowering, array/slice/map fast-paths, and runtime ABI signatures.
6. **Depth 6 — Optimization Passes, Active-Firing Telemetry & Fallback Remarks (`--dump-ir-after=<pass>` & optimization remarks):**
   Inspect before/after textual IR diffs for every active pass (inlining, SROA, LICM, GVN/CSE, DCE, BCE, BigInt/overflow-check elimination, fusion, partial evaluation, vectorization, auto-parallelization, in-place reuse):
   - Confirm every transformation **strictly preserves semantics** (including overflow, division by zero, `NaN`/`-0.0`/FMA, aliasing, and ownership!).
   - **Verify Active Firing Across Every Pipeline Entrypoint (`readelf -rW`/`objdump` Census):** Confirm expected optimizations actually **fire in the real compiled binaries** (asserting non-zero emitted call/instruction counts for fast paths such as borrowed reads, in-place reuse, or SIMD loops) and audit **every** pipeline driver/wrapper (host build, cross build, JIT, incremental driver) so none accidentally skips runtime-symbol pre-interning or filters out valid candidates via a stale pass-summary bitmask that omits a helper variant!
   - Audit **Structured Optimizer Fallback / Remark Telemetry** (analogous to compiler optimization remarks): require the compiler to report exact source locations and reasons for every declined optimization (why a loop didn't vectorize/parallelize, why a bounds/overflow check stayed, why a struct failed SROA or downgraded from unique in-place reuse to a dynamic copy, why fusion/inlining bailed out).
7. **Depth 7 — Machine IR, Register Allocation & Peephole Optimization (`--dump-mir` / `--dump-peephole`):**
   Validate instruction selection, virtual-to-physical register assignment, live-range splitting, spill/reload placement, caller/callee-save sets, stack-frame layout & alignment, cold-path outlining, and every machine peephole rewrite (verified by an automated machine-IR verifier before byte encoding).
8. **Depth 8 — Codegen & Object/Binary Emission (`--dump-asm` + relocations + DWARF5):**
   Validate emitted instructions, symbol visibility/binding, relocation types/addends, `.rodata`/`.data`/`.bss`/metadata sections, and `-O3 -g` DWARF5 line/inline-frame mappings before handing off to Part II bottom-up disassembly.

### 3.2 Lexer, Unicode & Literals (Corner-Case Matrix)
- Invalid UTF-8 byte sequences (overlong encodings, lone surrogates `U+D800..U+DFFF`, truncated multi-byte sequences, values `> U+10FFFF`), NUL bytes in source and strings, BOMs, CRLF vs. LF vs. CR line endings, EOF without trailing newline.
- Bidirectional Unicode override/trojan-source characters in identifiers/comments/strings.
- String/char escapes (`\0`, `\x`, `\u{...}`, raw strings, multi-line strings, nested string interpolation containing quotes/braces/comments).
- Numeric literals at exact boundaries: `0`, `-0`, `2^31-1`, `-2^31`, `2^62-1`, `2^63-1`, `-2^63`, `2^63`, `2^64-1`, `2^64`, `2^128`, huge `1000`-digit integers, hex/oct/bin with separators, subnormal/overflowing floats (`1e-324`, `1e309`, `1.7976931348623157e308`).
- Deeply nested comments (if supported) and unterminated tokens/strings/comments.

### 3.3 Parser & Grammar (Corner-Case Matrix)
- Operator precedence and associativity (unary minus vs. power/member access/method call, chained comparisons, bitwise vs. equality, short-circuit `&&`/`||`, ternary/`if`-expression, pipeline operators).
- Statement termination & empty statements (`;`, `;;`, trailing semicolons after block expressions vs. statements, newline sensitivity).
- Ambiguous constructs: generic `<`/`>` vs. shift `>>` vs. comparison, struct literal vs. block after `if`/`while`/`for`, trailing commas, empty tuples/records/arrays/blocks.
- Pathological nesting: 1,000+ nested parentheses, blocks, `if/else if` chains, binary expressions, and types (must not stack-overflow the compiler!).
- Syntax error recovery: malformed input must emit clear diagnostics with accurate spans and never panic, hang, or enter infinite token-reconsumption loops.

### 3.4 Name Resolution, Scoping & Modules
- Variable/type/function/field shadowing across nested scopes, closures, loops, and match arms.
- Two different modules defining identically named functions, structs, or types (compiler/linker/proof-auditor must NEVER deduplicate by bare unqualified name!).
- **Inherent vs. Extension Method Visibility Across Transitive Imports:** Distinguish **inherent public methods** (defined in the same module as the receiver nominal type) from **third-party extension methods** (defined in a different module from the receiver type). Never flatten all workspace methods into a single global table (which leaks unimported extension methods and masks ambiguous conflicts), and never strip inherent public methods from lexical scopes (which breaks callers that transitively receive a value of type `A::T` through an intermediate module `B` without directly importing `A`). Verify all four cases: (1) transitive inherent public methods succeed, (2) `local`/private inherent methods stay uncallable outside their defining module, (3) unimported extension methods fail closed, and (4) conflicting imported extension methods (or an extension colliding with an inherent method) fail with an ambiguity diagnostic.
- **Zero Unqualified-Key Global Layout/Tag Maps & Narrowing Provenance:** Never store named-variant field orders, payload schemas, or type layouts in flat global maps keyed solely by an unqualified tag/constructor/field name—importing two modules that define `#some(lo:, hi:)` vs. `#some(left:, right:)`, or `#pair(x:, y:)` vs. `#pair(y:, x:)` in opposite orders, will silently clobber layouts and swap fields at runtime! Preserve per-alias and per-module schema provenance across constructors, patterns, and flow-sensitive type-narrowing (`if is`, `match`, `&&`, destructuring), and test both disjoint-label and opposite-order same-tag imports explicitly.
- Mutual recursion (functions, types, traits/interfaces), forward references, cyclic imports (clean rejection or proper handling), diamond imports, re-exports, and private visibility enforcement.
- Incremental compilation & `.ir`/interface caching:
  - Changing a function body vs. changing its signature, exported type, constant, annotation, or transitive dependency.
  - Editing a file's mtime/content, deleting a file, or corrupting a cache file (must fail closed or safely rebuild, never silently serve stale object code or treat corrupt cache as empty success!).
  - Verify incremental builds actually skip parsing/recompiling clean units AND match a clean from-scratch build bit-for-bit.

### 3.5 Type System, Generics & Pattern Matching
- Subtyping, coercion, and width narrowing across primitives (`i8..i128`, `u8..u128`, arbitrary-precision `int`, range-refined `int[lo..=hi]`, `f16..f128`), ensuring narrow/refined types never accidentally box or shadow wider match arms.
- Generics/polymorphism: nested generics, recursive generic types, trait/interface bounds, higher-ranked functions, closures capturing generic/local variables, monomorphization cache key collisions (e.g., `Vec<i32>` vs. `Vec<u32>`).
- Sum types / tagged unions / ADTs:
  - Multiple constructors with **same tag name / different arities** or zero-payload vs. pointer-payload vs. scalar-payload variants (a notorious source of UAF and double-boxing bugs!).
  - Nested deep patterns, OR-patterns, guards mutating or referencing moved bindings, wildcard/rest patterns, and exhaustiveness/reachability checking.
- Structural vs. nominal records/structs, field-order independence, default arguments, optional/named arguments, and method dispatch precedence.

### 3.6 Exception & Checked-Error Handling
- **Propagation Completeness:** Errors and exceptions raised inside deeply nested calls, loops, comprehensions, closures, higher-order functions (`map`/`filter`/`reduce`), iterators, dynamic dispatch, and FFI callbacks must propagate cleanly without being dropped, overwritten, or corrupted.
- **Unignorable Error Guarantees:** If the language requires explicit error handling (checked exceptions, `Result`/`Either`, typed error returns), verify that *every* fallible expression (`a[i]`, `a / b`, `parse`, `io`, etc.) either has a static proof eliminating the failure or forces handling—never silently falling through or swallowing into `0`/`null`.
- **Bounds & Compound Expressions:** Verify error checks on compound expressions (e.g., `div`/`mod` inside array indices, `if` conditions, default args, match scrutinees) rather than only top-level bindings.
- **Resource Cleanup on Error / Abort Paths:**
  - Every scope-exit, destructor, or linear-cleanup handler (`defer`/`finally`/`Drop`/RAII/abort hooks) MUST run in exact LIFO order when exiting via normal return, early return, `break`/`continue`, exception/error unwind, or panic.
  - Under Valgrind / strict leak checking, **error paths must leak `0` bytes and `0` live objects** (test throwing/failing in the middle of allocating containers, strings, BigInts, file descriptors, and nested structs!).
- **Handler Arity & Payload Safety:** Matching/catching an error variant must validate payload type/arity and preserve RC/GC ownership of both the error payload and live locals on the unwind path.
- **Zero-Crash Boundary Conditions:** Division/modulo by zero, out-of-bounds indexing (negative, `== len`, `INT_MAX`), integer overflow, invalid UTF-8 decoding, stack overflow, and OOM must trigger defined language errors/traps—never UB, SIGSEGV, or heap corruption.

### 3.7 Advanced Static Checks (Ownership, Contracts, Capabilities, Taint, Units, Constant-Time)
If the language includes static verification passes, audit every single one for **soundness (fail-closed)** with negative controls:
- **Contracts (Preconditions / Postconditions / Invariants):** Never pass an unknown/unproved solver verdict as verified! Verify caller obligations at every call site, loop invariant initialization + preservation, and constructor/mutator invariants. Never feed unproved contracts into bounds-check elimination (BCE) or dead-code elimination!
- **Capabilities / Effects / Purity:** Enumerate *every* side-effecting resource (`fs`, `net`, `stdio`, `env`, `process`, `clock`, `random`, `FFI`, global mutable state, non-termination). Verify transitive enforcement across direct calls, indirect calls/closures, record-stored closures, nested pure functions inside impure callers, and dynamic libraries. Never overload a single `"impure"` lattice sentinel to represent both an *unknown non-callable data value* (a parameter, literal, arithmetic temporary, or helper-returned scalar) and a *known impure callable/closure*: passing plain data variables as ordinary call or shorthand-constructor arguments must not trigger closure-effect rejection, whereas directly calling them, passing them to a higher-order callback slot, invoking an unknown field/method on them, or passing a known impure closure variable as an argument MUST fail closed.
- **Taint / Security Labels:** Verify taint propagation through containers, string formatting, slicing, and control flow; enforce security-sink checks generally (not hardcoded allowlists of a few names!) and scope-bound sanitizers so HTML sanitization never clears SQL taint.
- **Graph-Shaped Type, Struct & Alias Traversals (`O(V + E)` Worklist & Leaf-Aware Cutoffs):** Never traverse recursive structs, ADTs, or type aliases via unmemoized recursive tree DFS with a fixed depth decrement per field: diamond-shaped type graphs blow up exponentially (`O(b^depth)`) and hang the compiler, while an unconditional `depth <= 0 -> fail-closed` fallback falsely poisons clean deep primitive leaves (`int`, `bool`, `String`). Use a visited-set `O(V + E)` iterative worklist (memoizing per-type summaries), and only apply a fail-closed depth cutoff when the node at `depth == 0` genuinely requires further structural or alias expansion. Always include both a deep clean diamond-DAG negative-perf/false-positive test and a deep tainted/secret positive-detection test.
- **Physical Units / Dimensions:** Verify unit tracking and rescaling across returns, struct fields, map/array inserts, conditionals, `match`, bare literals, `sqrt`/powers, and affine offsets (e.g., Celsius/Kelvin).
- **Constant-Time / Cryptographic Annotations:** Verify zero secret-dependent branches, memory addresses/table lookups, variable-time division/shift instructions, and complete scrubbing of secrets from registers and stack spill slots—without accidentally skipping RC drops on public BigInts/objects in the same function.
- **Linearity / In-Place / Allocation-Free Contracts:** Check *every* AST/IR construct (`loop`, `for`, `match`, `else`, tuples, closures, indirect calls, COW downgrades) for hidden heap allocations.
- **Dataflow, Range Proofs & Outlining/Auto-Par Fact Propagation:**
  - Use **edge domination**, never mere block domination, when propagating branch facts (`if x < n`).
  - Bound/widening fixpoints must fail closed to `Top` (`Unknown`), NEVER to `safe`/`non_bigint`/`in_bounds`!
  - Account for memory aliasing, external calls, indirect calls, and higher-order callbacks when invalidating facts.
  - **Preserve Nominal Struct Identity & Cross-Module Built-In Collection Facts Across Fixpoints/Branches:** In flow-sensitive range/refinement checkers, never demote a valid nominal struct functional-update (`s with { f = v }`) into an anonymous structural record: doing so breaks `#record <= #struct` loop-fixpoint convergence (widening the entire struct accumulator to `Top`/`Any`) and breaks `#union` subtyping across `if`/`match` branches unless `#union` is handled uniformly on the LHS against every RHS type. Likewise, always pass real call-site expression/node IDs (never sentinel `-1`) into shorthand/punned argument range checks so enclosing local bindings are enriched, and propagate built-in container length tags across imported struct fields and return types while keeping user structs with custom `len: int` fields strictly fail-closed.
  - Whenever an outlining pass (auto-parallelization, worker-closure lifting, coroutine/async lowering, cold-path outlining) extracts a body into a separate function, verify that outer proven bounds/non-negative/refinement guard facts either propagate soundly into the outlined unit OR re-check fail-closed, that failure/error atoms in the inferred return type are never silently stripped, and that shadowed loop/local variables resolve to their exact lexical binding!

---

## 4. Phase 4 — Numerical Correctness & Precision Verification

Numerics bugs are subtle, silently corrupt scientific/ML/financial results, and frequently drift between backends or between fast and slow paths. Audit every numeric domain systematically:

### 4.1 Fixed-Width Integers, Multi-Slot ABI Accounting & Width × Builtin Completeness
- Verify that every integral type whose domain fits in a machine primitive (`i8..i64`, `u8..u64`, and 2-word `i128`/`u128`) lowers to primitive machine operations—never unnecessarily boxing into BigInt.
- Verify loop-carried variables, casts, and constants stay narrowed to the smallest fitting primitive (e.g., a bounded `i64` loop counter `k = k + 1` must not widen to `i128` or emit runtime conversion calls on constant `0`), **while ensuring unannotated loop variables initialized from a narrow/unsigned refined carrier (e.g., `u8` for `0..=200`) widen automatically before loop-header creation whenever any loop-body update can step outside that narrow carrier (e.g., `rem' = rem - 2` reaching `-1`)**—otherwise silent wrap-around (`-1 -> 255`) turns a terminating loop into an infinite loop!
- **ABI Multi-Slot Parameter Indexing Parity:** Whenever a type spans multiple ABI registers/slots (`i128`/`u128`, fat slices, tagged unions, hidden `sret` pointer), audit every parameter-indexed metadata, range-proof, liveness, and debuginfo table so logical parameter indices never drift from physical ABI slot indices—always test a function whose *first* parameter is a multi-slot type (`i128`/union) followed by bounded/checked parameters!
- **Full Width × Builtin / Cast / Constant-Folder / Range-Table Matrix:** Cross every numeric width (`i8..i128`, `u8..u128`, `BigInt`, `f16..f128`) against every builtin, intrinsic, cast, constant folder, range table, and formatter:
  - Test **narrowing casts** (`int -> i8/u8/i16/u16/i32/u32`) to confirm actual width reduction/wrapping (never silent no-ops!), **mixed-width bitwise ops** (`bitAnd(BigInt, u64)` without truncating mod `2^64`!), **unsigned `bitNot`**, **constant/identity folds of wide values (`> 2^64`)** preserving high words, **string interpolation & serialization** on every width, and **bit-counting intrinsics (`popcnt`, `clz`, `ctz`, `ilog2`)** on multi-limb BigInts (proving they NEVER count heap-pointer bits and range tables NEVER cap `ilog2` at 64 for arbitrary-precision integers!).
- Test **signed vs. unsigned** comparisons, right shifts (arithmetic `sar` vs. logical `shr`), widening (sign-extend vs. zero-extend), and narrowing truncation across all backends.
- Test shift edge cases: shift by `0`, `width - 1`, `width`, `> width`, and negative shift amounts (must match language spec, never invoke C/hardware UB like x86 `shl` masking mod 64 if the spec defines saturation/error/BigInt!).
- **Left-Shift Sign-Bit Overflow in Non-Negative / Range Dataflow:** Whenever an unchecked left-shift (`shl`) operates on a non-negative integer—especially inside sign-extension idioms `(x << (W - k)) >>_s (W - k)` for narrow signed types (`i8`/`i16`/`i32`)—shifting a `1` bit into the sign bit produces a **negative** two's-complement value! Range, sign, and non-negative dataflow passes MUST clear `non_negative` (widening to signed `Top`) whenever a left-shift can reach the sign bit; otherwise downstream arithmetic right-shift (`sar`) or overflow-elimination passes miscompile negative narrow integers (such as `i8(-128)`) at `-O2`/`-O3`.

### 4.2 Arbitrary-Precision Integers (BigInt) & Overflow Semantics
- **In-Band Tag / NaN-Box / Pointer-Tag Aliasing:** If small integers and BigInt handles share a machine word (e.g., tagged pointers or reserved bit prefixes), explicitly test **the exact reserved tag boundary values** as ordinary user integers, constants, bitwise results, arithmetic outputs, match scrutinees, and array elements! An unchecked ALU op or constant folder producing the reserved bit pattern will silently alias a live heap handle and cause catastrophic UAF/corruption.
- **Handle-vs-Value Confusion:** Verify `==`, `!=`, `<`, `<=`, `hash`, `sort`, Map/Set lookup, `to_string`, and `to_float` operate on the **mathematical value**, NEVER raw handle pointers/IDs (test equal BigInts created via two different computations!).
- **BigInt Memory Safety (RC/GC):** Test BigInts inside flat arrays, boxed structs, pairs, maps/trees (insert, overwrite, 2-child delete), closures, global constant caches, default parameters, and borrowed FFI/runtime calls under Valgrind `0/0`.
- **Global Fast/Slow Path Poisoning:** Ensure creating a single BigInt (or compiler-internal 64-bit bitmask constant) does NOT permanently force unrelated integer hot loops into slow runtime calls.
- **Algorithmic & Edge-Case Verification:** Test 0, ±1, limb boundaries (`2^30`, `2^32`, `2^62`, `2^63`, `2^64`), Karatsuba threshold crossings (`N-1`, `N`, `N+1` limbs), Knuth Algorithm D quotient-estimate `qhat` adjustment & add-back corner cases, huge decimal parse/format, unbounded `gcd`/`isqrt` (no silent fixed-iteration caps!), and DoS limb caps.

### 4.3 Division, Modulo & Remainder Unification
- Explicitly pin down the language's specification for `div`, `mod`, `/` and `%` on all 4 sign quadrants `(+,+)`, `(-,+)`, `(+,-)`, `(-,-)`, plus `INT_MIN / -1`, `b == 0`, and (if Euclidean with positive modulus) `b <= 0`.
- **Cross-Path & Cross-ISA Parity:** Hardware `idiv`/`sdiv`/`div` is truncating-toward-zero! If the language specifies Euclidean or floor division, test **every** execution path: interpreter, JIT, unoptimized AOT, optimized AOT (including strength-reduced power-of-2 / magic-multiplier division!), BigInt slow path, and every target ISA (x86-64, ARM64, RISC-V, Wasm).

### 4.4 IEEE-754 Floating Point (`f32`, `f64`, `f128`, Narrow AI Floats)
- **Special Values Matrix:** Test every arithmetic op, comparison, `min`/`max`, cast, and math function with: `+0.0`, `-0.0`, `+Inf`, `-Inf`, quiet `NaN`, signaling `NaN`, negative `NaN`, `DBL_MIN` (smallest normal), `DBL_TRUE_MIN` (smallest subnormal), `DBL_MAX`, `±2^53`, `±2^63`.
  - Check `NaN == NaN` (`false`), `NaN != NaN` (`true`), `NaN < x` (`false`), `-0.0 == +0.0` (`true`), `1.0 / -0.0 == -Inf`, `min`/`max` NaN semantics (IEEE-754 `minNum`/`minimum` across x86 `minsd`, ARM64 `fminnm`, GPU PTX `.NaN`, SPIR-V `NMin`).
  - Check sorting `[f32]`/`[f64]` containing negative values, `-0.0`, `+0.0`, `±Inf`, and `NaN` (watch for bitwise-reinterpreted float sorts that sort negative numbers backwards!).
  - Check `Map`/`Set` keys and structural equality on `NaN` and `-0.0`.
- **No Unsound Algebraic Float Optimizations:** Unless the user explicitly opts into fast-math / relaxed floating-point mode, NEVER fold `x * 0.0 -> 0.0`, `x - x -> 0.0`, `x + 0.0 -> x`, `x / x -> 1.0`, reassociate `(a + b) + c`, or split/contract FMA! (Check every vectorization and backend peephole pass—SIMD/NEON/RVV passes routinely break strict IEEE-754 by splitting explicit `fma` or reassociating dot products!)
- **Subnormals:** Verify runtime routines (tensors, linear algebra, `libm`, narrow-float rounding) never reject or flush subnormals to zero unless specified.
- **Float <-> Int & String Conversions:** Test float-to-int with `NaN`, `±Inf`, `±2^63`, `±2^64` (Wasm `i64.trunc_f64_s` traps unless guarded!). Test string-to-float with `"inf"`, `"-inf"`, `"nan"`, `"1e309"`, `"1e-325"`, `"0.1"`, and round-trip Ryū/Grisu/Dragonbox formatting.
- **Narrow Floats (`f16`, `bf16`, `fp8`, `fp4`) & `f128`:** Verify they are NOT silently aliased to `f64`, check OCP/IEEE rounding + subnormals + saturation/NaN encodings, and verify packed/dense array element strides (not hardcoded to 8 bytes!).

### 4.5 Transcendental / `libm` Accuracy Oracle (`<= 0.5 ULP` / Documented Bound)
- If implementing custom `no-libm` or cross-platform math functions (`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `exp`, `exp2`, `expm1`, `log`, `log2`, `log10`, `log1p`, `pow`, `sqrt`, `cbrt`, `hypot`, `sinh`, `cosh`, `tanh`, `fmod`):
  - **Consolidate to ONE canonical implementation** (never keep divergent copies in runtime, Wasm embed, and stdlib!).
  - Test against an **arbitrary-precision oracle (e.g., GNU MPFR at 256-bit precision)** across:
    * Exact special values & quadrant boundaries (`0`, `±π/2`, `±π`, `1`, `e`).
    * Tiny values near `0` (cancellation cliffs in `expm1`, `log1p`, `sin(x)-x`).
    * Huge arguments (`1e10`, `1e20`, `1e100`, `1e308`)—naive Cody-Waite reduction loses **tens of thousands of ULPs**; require Payne-Hanek range reduction!
    * Subnormals and near-overflow inputs (`hypot(1e308, 1e308)`, `pow(1.0000001, 1e7)`, `sqrt(1e308)`).
  - Verify `<= 0.5 ULP` (correctly rounded) or strictly within the documented ULP budget with zero catastrophic outliers.

### 4.6 Rationals, Complex/Hypercomplex, Autodiff, Quadrature & Linear Algebra
- **Exact Rationals:** Verify unbounded GCD normalization, exact 0-ULP rational-to-float rounding (avoid double-rounding via intermediate `f64` division!), exact decimal parsing beyond 18 digits, and `#divByZero` trapping (never silent `0/1`).
- **Complex / Quaternions / Octonions:** Use hardware `sqrt` (never fixed-step Newton loops that diverge at `1e308`), Smith's overflow-safe scaled division, IEEE `NaN`/`Inf` propagation, non-commutative division rules (`q1 * inv(q2)` vs. `inv(q2) * q1`), and verify transcendental extensions don't zero higher imaginary lanes.
- **Autodiff & Symbolic Math:** Check kinks (`abs(0)`, `max(x, x)`), multi-variable partials/axes, higher-order derivatives, cycle guards on inline expansion, exactness vs. analytic derivatives (not hidden finite-difference fallbacks!), and safe float simplification rules.
- **Adaptive Quadrature & Linear Algebra:** Verify adaptive loops truly subdivide until `tol`/`max_depth` with `NaN`/`Inf` termination guards; verify matrix dimension checks, pivoting/singular-matrix handling, and shape checking.

---

## 5. Phase 5 — Traditional Fuzzing, Structured Differential Fuzzing & Concolic Testing

Unit tests only test the edge cases humans thought of. Combine **three complementary automated bug-finding engines**:

### 5.1 Coverage-Guided Traditional Fuzzing (Crash & Hang Discovery)
- Target every untrusted input boundary with coverage-guided fuzzers (libFuzzer / AFL++ / custom coverage fuzzer):
  - Lexer & parser (raw arbitrary bytes → must never crash, OOM, leak, or hang).
  - Formatter (`fmt(fmt(src)) == fmt(src)` idempotence + `parse(fmt(src))` equivalence).
  - Binary/wire codecs, deserializers, `.ir`/metadata readers, archive/compression/JSON/UTF-8 decoders.
  - LSP/MCP JSON-RPC framing & incremental document edits.
  - Runtime allocators, BigInt parser, string-to-float parser.

### 5.2 Grammar/AST-Aware Structured Differential Fuzzing (Miscompilation Oracle)
Random bytes rarely get past the parser. Build a **type-directed / grammar-aware program generator** producing valid, complex programs containing:
- Deeply nested loops, `if`/`else`, `match` on multi-variant unions, closures, recursion, early returns, exceptions/checked errors, shadowing, structs/records, persistent/mutable arrays & maps, BigInts, IEEE-754 floats, bitwise/div/mod ops, and parallel loops.
- Run **4-way differential oracle testing** on every generated program:
  $$\text{Reference Interpreter} \equiv \text{Unoptimized (-O0)} \equiv \text{Optimized (-O3)} \equiv \text{Cross-ISA Targets (x64 / ARM64 / RV64 / Wasm)}$$
  Assert **bit-identical stdout, stderr, exit code, and `0/0` Valgrind / zero live objects at exit** across all tiers!
- Minimize any discrepancy automatically (delta debugging / AST shrinking) and commit the minimal reproducer as a permanent Red-Then-Green regression test (§0.1).

### 5.3 Concolic & SMT-Guided Path Exploration
Coverage fuzzing struggles to penetrate narrow branch conditions (a reserved 64-bit tag prefix or magic constant, `a * b == c`, deep arithmetic/overflow invariants, complex CFG joins).
- Apply **concolic execution** (concrete execution paired with symbolic path-constraint collection solved by an SMT solver such as Z3/Bitwuzla) on:
  - Type-checker / range-analysis / bounds-check-elimination / BigInt-elimination predicates (asking the solver: *"find inputs where static analysis claims safe/in-bounds/non-overflow, yet concrete semantics disagree!"*).
  - Division/modulo strength reduction, bit-twiddling peepholes, and algebraic rewrite rules (Translation Validation / Alive2-style equivalence checking: verify $\forall \vec{x}, \text{Pre}(\vec{x}) \implies \text{Old}(\vec{x}) = \text{New}(\vec{x})$ including poison/UB/overflow/NaN!).
  - Runtime boundary logic (slab size-class arithmetic, UTF-8 decoders, binary protocol parsers, BigInt carry/borrow paths).

### 5.4 Mutation Testing & Cache-Poisoning Torture
- **Verification / Compiler Mutation:** Deliberately inject faults into emitted IR, `.ir` caches, proof certificates, and dependency graphs (flipping a type tag, mutating an exported signature, dropping a precondition, poisoning a cache entry) and assert `>= 98%` planted-fault kill rate.

---

## 6. Phase 6 — Top-Down Deep Profiling, Copy/CoW Elimination & Real-World Bottleneck Hunting

Enable emitting full source-line and inlined-frame debug info (**DWARF5** `.debug_line`/`.debug_info` or CodeView/PDB) **on fully optimized `-O3` binaries without perturbing hot `.text` codegen** (plus an optional frame-pointer flag `-fno-omit-frame-pointer` for exact call-stack unwinding). Verify debug info with `readelf --debug-dump=decodedline`, `addr2line`, and `perf annotate -l`.

### 6.1 Iterative Profiling Loop (CPU, Syscalls, Peak RSS, Serial Phases & PGO)
Run an **iterative self-compile & benchmark profiling loop** (especially on the compiler compiling itself!):
1. **CPU & Microarchitecture Hotspots (`perf` / `callgrind`):**
   ```bash
   perf record -F 99 -g --call-graph fp -o prof.perf.data -- <cmd>
   perf report -i prof.perf.data --stdio --no-children --sort=symbol --percent-limit=0.25
   perf report -i prof.perf.data --stdio --children --sort=symbol --percent-limit=1.0
   perf annotate -l <hot_symbol>
   ```
   *(Use `--call-graph dwarf` when frame pointers are omitted, or `--call-graph fp` when frame pointers are preserved for low-overhead 0-lost-sample multi-core captures; watch for frameless hand-assembled runtime leaf helpers whose immediate caller frame is skipped by FP unwinding!)*
   Look immediately for:
   - **Accidental Quadratic/Cubic Compiler Passes (`O(N^2)`, `O(N^3)`, `O(N^4)`):** Repeated linear scans over all functions/blocks/instructions, dominator recomputation inside inner loops, repeated BFS reachability, `O(N)` vector removals, or `RC == 2` COW cloning of large compiler tables inside fixpoint loops! Replace with `O(1)` CSR adjacency indices, single-pass prescans, bitsets/packed integers, and verified in-place mutation.
   - **Per-Expression Rebuilding of Workspace/Function Metadata Tables & Coarse Workspace Feature Flags:** Never rebuild a workspace-wide or multi-module table (unit/dimension tables, alias maps, overload tables, capability registries) or walk an entire enclosing function body inside an expression-level lowering hook: a single optional feature facet in one module (such as physical units or contracts in one stdlib file) can disable a workspace-wide fast-skip flag across a 100+ module codebase and explode compile time to `O(exprs * units^2 * decls)` and tens of GB of RSS! Precompute per-unit metadata tables **once** in a single linear `O(U + E)` topological sweep over workspace views, cache per-function scoped tables **once** per function (keyed by `(unit_idx, fn_idx)` so callee-context rewrites never read stale caches), and compute per-unit **transitive import reachability** flags so unrelated modules still hit the zero-cost fast skip. Always profile a large multi-module workspace that exercises optional feature facets, not just the self-hosted compiler (which may not use those facets!).
   - **String/Formatting/Hash Churn:** Debug formatting in hot hashing paths, redundant UTF-8 validation, repeated AST/type hashing without memoization, or byte-by-byte `O(L^2)` string/stream decoding.
2. **Syscall Profiling (`strace -c` / `strace -f -T`):**
   Catch hidden OS storms! Common culprits include:
   - Per-call `mmap`/`munmap` instead of pooled slabs/arenas.
   - Per-probe `getpid`/`process_vm_readv`/`mprotect`/`rt_sigaction` on hot runtime paths.
   - Re-reading/re-`stat`-ing the same source/header/cache files thousands of times instead of caching in memory.
3. **Heap & Peak-RSS Profiling (`valgrind --tool=massif`, `heaptrack`, `jemalloc` prof, `/usr/bin/time -v`):**
   - Identify what drives Peak RSS (retained ASTs after IR lowering, unfreed per-function IR/CFG scratch arenas, overly large slab pages, cloned arrays, or `8x`-bloated boxed byte arrays `[[int]]` instead of packed `[u8]`).
   - Reuse per-worker scratch arenas across functions and drop dead compiler phases immediately after lowering!
4. **Serial Execution Bottlenecks & Loop-Backbone Parallelization:**
   - Measure `User / Elapsed` CPU utilization per phase (`top`, `perf sched`, per-phase wall-clock timers). If a compiler or parallel runtime sits on 1 core for minutes, trace why: missing parallel fan-out across units/functions, narrow BFS dependency waves, global lock contention, or a single giant monolithic function blocking the tail.
   - **Serial-Backbone Auto-Parallelization:** When a loop's outer control backbone must advance sequentially (e.g., cursor stepping, stream decoding, worklist popping) while its per-item body is independent and pure, use a low-cost loop unroller/dispatcher to spawn parallel work units for each item as a function of the loop state and deterministically collect the results into the output list/map at the end.
5. **Profile-Guided Optimization (PGO):**
   - Collect representative execution profiles (compiler self-compiling + benchmark workloads) to drive hot/cold code splitting, inlining thresholds, branch layout, and indirect-call devirtualization.
   - Measure before/after PGO on unloaded Core-0 PMU counters to verify real speedup (not noise) and preserve deterministic builds when profiles are fixed.
6. **Repeat Until Converged:**
   `Profile -> Fix Top Hotspots -> Run Full Tests + Valgrind 0/0 -> Re-Bootstrap -> Re-Profile` until compile time, runtime vs. C, binary size, and Peak RSS hit target budgets!

### 6.2 Finding & Eliminating Unnecessary Copies, Copy-on-Write (CoW) Storms & Redundant Allocations
Unnecessary deep copies and accidental CoW (`RC > 1`) cloning are among the **single largest silent performance and RAM killers** in functional, persistent, reference-counted, value-semantic, and immutable-by-default languages—routinely wasting **hundreds of gigabytes of memory bandwidth** inside code that looks `O(N)` on paper! Hunt and eliminate them systematically:

1. **Instrument Opt-In Runtime Copy/CoW Telemetry:**
   Build an opt-in, zero-overhead-when-off runtime telemetry mode (controlled by an environment variable or flag checked via a single cached boolean) that atomically counts **every** slow-path copy/clone event and total bytes copied—broken down by kind:
   - Array/vector element-update CoW count & bytes copied
   - Array/vector growth/append CoW count & bytes copied
   - Record/struct/object clone count & bytes copied
   - Shared field-extraction fallback count (proves when in-place field stealing failed because the parent container had `RC > 1`!)
   - Map/tree/string deep copies & slice materializations
   Emit a concise summary to `stderr` at clean exit. Always verify zero output when disabled, and track total bytes copied across every optimization round until accidental copy volume drops by orders of magnitude (e.g., from hundreds of gigabytes to near-zero).
2. **Attribute Every Gigabyte to Exact Callers (`perf script` + Caller Aggregation):**
   Record a frame-pointer profile (`perf record -g --call-graph fp -F 99`) during a representative workload and aggregate `perf script` stacks by the immediate non-runtime caller of your CoW clone, container-builder, field-extraction, and allocator helpers. Fix the top 10 callers first—typically 5–10 call sites account for `> 80%` of all copied bytes!
3. **Eliminate the Nine Canonical Unnecessary-Copy & CoW Anti-Patterns (Fix BOTH the Compiler AND Hot Source!):**
   - **Anti-Pattern 1 — Nested-Loop Borrow Aliasing (`RC=2` / `RC=3`):**
     Passing an outer-loop container accumulator into an inner loop that mutates and returns it frequently keeps the outer variable live across the inner loop (especially if the outer binding is conditionally updated or retained in the outer loop header), turning an `O(N)` update loop into **`O(N^2)` full-container CoW clones** on every inner iteration!
     *Fix:* Flatten nested loops into a single loop or move-and-consume cleanly at source level, AND teach the compiler's ownership/RC pass to move dead outer-loop values into inner loops without retaining (and emit an optimization remark whenever a loop-carried container downgrades from unique `RC=1` to shared `RC>1`).
   - **Anti-Pattern 2 — Multi-Use Struct/Record Field Reads Blocking In-Place Field Stealing:**
     Reading the same struct field twice before updating the struct—e.g., referencing `rec.field` in both arms of an `if`, or reading `rec.arr.len` / `rec.arr[i]` and then mutating `rec.arr` in a functional record-update expression—gives `rec.field` multiple uses while `rec` stays live, preventing single-use in-place field extraction and forcing a full CoW clone on **every single operation**!
     *Fix:* Destructure the record or bind each mutated field to a single local *once* before reading and updating it, AND upgrade the compiler's unique-field-steal pass so prior read-only uses of a field do not block stealing on its final mutating use!
   - **Anti-Pattern 3 — Reading a Record/Container *After* Calling a Mutating Helper:**
     Writing `next = mutate(obj, x); y = read(obj.field);` extends `obj`'s lifetime across `mutate(obj)`, guaranteeing `RC >= 2` inside `mutate` and forcing CoW clones on every mutated field!
     *Fix:* Hoist all scalar reads from `obj` *before* calling `mutate(obj)` so `obj` is dead (last use) upon entering `mutate` (and teach the compiler's pure-read hoisting pass to hoist safe pre-mutation reads automatically!).
   - **Anti-Pattern 4 — Aliasing a Read-Only Input Into a Mutable Loop Accumulator:**
     Initializing a mutable loop variable from an input struct's array (`local = input.arr`) while continuing to pass `input` to helper queries inside the loop body keeps `input.arr` at `RC >= 2`!
     *Fix:* Keep `input` read-only and accumulate modifications into a small local delta/window buffer (e.g., sized to the current block/tile rather than cloning a whole large array!).
   - **Anti-Pattern 5 — Double-Allocation Container Builders (Temp Buffer + Copy + Free):**
     Lowering a comprehension or array fill (`for _ in 0..n { val }` or `for i in 0..n { f(i) }`) by allocating a temporary scratch buffer, filling it, and then calling a container constructor that allocates a *second* buffer, copies all `n` words, and frees the scratch buffer wastes 2× allocations, 2× memory bandwidth, and 1 extra free on every container creation!
     *Fix:* Lower loop-invariant fills directly to a single-allocation repeat/fill constructor (with `O(1)` bulk RC retain when elements are reference-counted pointers), and lower general fixed-length comprehensions by writing directly into the final container's data buffer!
   - **Anti-Pattern 6 — Fallback / Exception-Edge Aliasing on Container Updates:**
     Writing an indexed update whose out-of-bounds error/fallback branch returns the original container keeps the original container alive across the update, forcing `RC=2` CoW on *every* update!
     *Fix:* Bounds-check first or return a lightweight empty/sentinel value on provably unreachable error branches, AND teach the compiler's ownership/RC pass that a proven-unreachable or sentinel-only error branch does not keep the mutated container aliased.
   - **Anti-Pattern 7 — Per-Iteration Small Allocations & Unnecessary Sorted Associative Maps/Sets:**
     Allocating tiny fixed-size arrays/tuples inside hot inner loops, or constructing balanced-tree (`Map`/`Set`) structures when keys are dense integers `0..N-1` or when an unsorted deterministic sequence produces the exact same result!
     *Fix:* Audit the entire codebase for unnecessary associative `Map`/`Set` constructions; replace dense integer maps with flat arrays, sparse unsorted sets with flat power-of-two intrusive hash tables or CSR adjacency tables, and small per-iteration arrays with in-place loops or scalarized tuples.
   - **Anti-Pattern 8 — Genuine-Sharing Diff/Overlay Views vs. Full-CoW Heuristics:**
     When ownership analysis proves that **both** the old and new versions of a large struct or collection are genuinely needed in the same phase/wave, full-object CoW on a tiny 1–2 field update is wasteful.
     *Fix:* Consider emitting a lightweight **diff/overlay view** over the underlying object where same-phase reads of the new version read through the overlay onto the base object for unmodified fields—enforcing strict write-before-read sequencing on the mutated next version to guarantee zero races—and automatically switching back to full CoW via a cost heuristic whenever overwrite density × read frequency makes scanning the overlay slower than copying once. Prove 100% behavioral equivalence across both paths!
   - **Anti-Pattern 9 — Redundant Re-Sorting & Missing Sort-Index Reuse:**
     Never re-sort the same map keys or collection (`O(N log N)`) on every pass invocation!
     *Fix:* Define a single consistent canonical natural ordering across all primitive and compound types (tuples, lists, structs, maps; plus custom comparators), cache the sorted-key index once (managed by the language's normal RC/GC lifecycle and properly pinned across parallel phases!), reuse the same index for reverse iteration, and propagate/copy the sort-order index to derived maps sharing the same key set.

### 6.3 Additional High-Impact Compiler & Runtime Failure Classes (Hard-Won Production Traps)
Beyond classic hotspots, explicitly audit every language implementation for these recurring, high-impact bug and slowdown classes:

1. **Global Fast-Path / Slow-Path Latch Poisoning:**
   - *Failure Mode:* Many high-performance runtimes guard inline machine fast paths behind a single process-wide flag (active arbitrary-precision integers, active debug hooks, active deopt/tracing, active GC write barriers). If **even one** long-lived constant—such as a module-level constant map containing an out-of-range integer (`2^64` or an unsigned 64-bit bitmask) pinned forever in a process-wide constant cache, or a single overflowing compiler-internal interval calculation—triggers that flag once and never releases it, **every hot loop across every thread silently drops onto the slow path (`+20–30%+` whole-program slowdown!)**.
   - *Audit & Cure:* Assert global slow-path flags remain `0` at phase boundaries on typical/self-compile workloads (`gdb` / runtime telemetry); never let process-wide constant caches permanently pin slow-path-triggering objects when only small entries are accessed; inspect every integer overflow guard (`mul`, `shl`, `add`, `sub`) for **Euclidean vs. truncating division rounding traps** (in Euclidean division, `INT64_MIN div 3` rounds toward $-\infty$, so `(INT64_MIN div 3) * 3 == INT64_MIN - 1` silently overflows into a BigInt!) and reserved-tag bit collisions!
2. **Unfolded Constant Conversions on Runtime/ABI Type Bridges:**
   - *Failure Mode:* Lowering fixed-width primitives (`i64`/`u64`) to tagged/boxed integers unconditionally emits a runtime conversion call even for compile-time constants that cannot collide with any reserved tag—turning a single immediate load (`movabs`) into a full function call with caller-save spills on *every* allocator header-magic check!
   - *Audit & Cure:* Fold known non-tag constants in BOTH lowering and constant-folding/SCCP passes, and disassemble hot runtime entrypoints (`alloc`, `release`/`drop`) to verify zero runtime conversion calls for constants.
3. **AST / IR Structural Split Bugs (Statements vs. Trailing Expression):**
   - *Failure Mode:* Whenever a block AST/IR stores its preceding statements in one field and its trailing value expression in a separate tail field, analyses, range provers, taint checkers, and ownership/cleanup walkers repeatedly traverse the statement list and forget the tail expression—producing recurring bugs whenever `if`, `match`, `loop`, or mutations appear in tail position.
   - *Audit & Cure:* Unify statements and trailing expressions into a single canonical sequence wherever possible; where separate, add systematic walker tests placing every control-flow and mutating construct in tail position.
4. **Optimization-Tier Invariant Drift (`-O0` vs. `-O3` Cold-Stub Clobbers & Simultaneous Phi/Param Eviction):**
   - *Failure Mode:* Turning off a lowering feature at `-O0` (e.g., disabling cold-stub caller-save wrappers in an "unoptimized" lowering mode) while liveness/register allocation still assumes those operations do not clobber caller-saved registers causes silent register clobbers and memory leaks **exclusively at `-O0`**! Similarly, linear-scan register allocators often mis-evict simultaneous entry/phi definitions whose live interval ends at the exact definition point, assigning two simultaneous inputs to the same physical register.
   - *Audit & Cure:* Execute every regression test suite, Valgrind `0/0` check, and zero-leak assertion across **all** optimization tiers (`-O0`, `-O1`, `-O2`, `-O3`)—never validate only `-O3`!
5. **Hidden Global Side-Table RC Races, Spinlock Contention & Cross-Platform Atomics:**
   - *Failure Mode:* Even when primary heap graphs are pinned/atomic before parallel dispatch, **hidden global side-tables** (cached sorted-key indices, interners, constant caches, stat buckets) can retain unpinned non-atomic RC objects shared across worker threads—causing memory/freelist corruption under high thread counts that never reproduces single-threaded! Meanwhile, global spinlocks destroy multi-core scalability, and hand-coded x86 `lock cmpxchg` breaks portability unless mirrored on ARM64 (LSE/LL-SC), RISC-V (AMO/LR-SC), and Wasm atomics.
   - *Audit & Cure:* Inventory *every* global mutable table and verify parallel-pinning coverage and thread-safe publication rules; audit *every* spinlock in both compiler and runtime and replace with lock-free per-buffer CAS or phase-separated write/read barriers using $O(1)$ carrier-detaching semaphores; verify portable atomic lowering across all target ISAs; run repeated high-thread-count vs. single-threaded bit-identical stress runs.
6. **Multi-Pass Redundancy, Inverted Filter Order & Trivial-CFG Allocation Bloat:**
   - *Failure Mode:* (a) Checking an expensive CFG BFS (`O(B+E)`) *before* a cheap `O(1)` syntactic/consumer check; (b) running the exact same analysis pass twice back-to-back (e.g., once to rewrite flags and again lines later to query the same flags); (c) double-validating IR inside both a pass and its pipeline wrapper; (d) running full dominator-tree + Euler-tour + predecessor-CSR builds (`10+` heap allocations) on trivial 1-block and 2-block functions (often 30–50% of all functions!); (e) executing heavy CFG passes without an `O(N)` op-presence pre-filter.
   - *Audit & Cure:* Order filter predicates strictly cheapest-first; fast-path trivial CFGs (`1` or `2` blocks); thread/cache dominator trees and block maps across non-CFG-mutating passes; audit pass wrappers for double validation and duplicate analysis calls.
7. **Bootstrap / Prebuilt-Archive Masking & Partial Symbol Scoping:**
   - *Failure Mode:* Build scripts silently copying a prebuilt runtime archive instead of rebuilding from source (hiding new runtime fixes or profiling hooks!), or applying build-time symbol/flag specializations to only a subset of runtime object files while hot array/slab objects still branch on process-global slow-path flags.
   - *Audit & Cure:* After every runtime rebuild, verify with `nm`/`objdump` that newly added symbols/instrumentation are actually present in the archive and linked binary, and clean stale build/cache directories before certifying a release.
8. **Cross-Pass Instruction-ID / Side-Table Remapping Drift & Block-Leader Scheduling Corruption:**
   - *Failure Mode:* When an optimizer deletes, reorders, or compacts IR instructions, any out-of-band side table keyed by instruction index or vreg ID (e.g., serialization element-type maps, metadata arrays, source-location tables) silently drifts to point at the *wrong* instruction—causing silent wrong output whenever a dead/unused literal precedes a live operation! Likewise, machine instruction schedulers can accidentally hoist a branch-target block leader out of position, jumping into the middle of a reordered sequence.
   - *Audit & Cure:* Store semantic metadata directly on IR nodes or remap/invalidate every side table in lockstep inside every IR-compacting/DCE/CSE pass; pin block-leader and label-bearing instructions in every scheduler; write tests interleaving unused/dead literals and expressions right before live serializations/ops at `-O0` AND `-O3`!
9. **Self-Allocation Inside Allocator / Runtime-Internal Code Paths (`-O0` Boxing Traps):**
   - *Failure Mode:* When a custom allocator, RC/GC helper, or graph-pinning routine is implemented in the language itself, composite returns (tuples, unions, closures) that scalarize cleanly at `-O3` can silently heap-box at `-O0`, causing infinite recursion or freelist corruption inside the allocator itself!
   - *Audit & Cure:* Audit compiled allocator/RC/GC/freelist object files at **both `-O0` and `-O3`** (`nm -u` / `objdump`) to assert zero unintended calls to general heap-allocation/boxing routines from inside memory-management internals.
10. **Fixed-Capacity Runtime Caches & Memoization Ownership Corruption:**
    - *Failure Mode:* Automatic memoization tables, string/type interners, and runtime lookup caches built with fixed-size open-addressing arrays silently stop caching past their initial load threshold, or drop/fail-to-retain heap-allocated keys and return values (BigInts, strings, structs), causing UAF or leaks.
    - *Audit & Cure:* Stress every memoization and runtime cache well past its initial capacity (verifying dynamic growth/rehash) using heap-allocated keys & values under Valgrind `0/0` and strict live-object assertions!

---

# PART II — BOTTOM-UP VALIDATION (EMITTED BINARY & RUNTIME → ROOT CAUSE)

Bottom-up validation trusts **only what actually lands in the final binary and executes on hardware**. It inspects disassembled machine code directly, compares it instruction-for-instruction against an established C compiler solving the same problem, exercises live memory safety under Valgrind, and proves cross-backend equivalence by executing every target artifact.

---

## 7. Phase 7 — Comprehensive C-Baseline Benchmark Suite & Bit-Identical Parity

Never claim a language is "fast" based on 2 microbenchmarks. Build a **broad, realistic, offline benchmark suite in idiomatic bare-metal C**, port every program idiomatically to your language, and measure **all five dimensions** simultaneously.

### 7.1 Required Benchmark Workload Taxonomy
Cover diverse hardware and compiler stress profiles:
1. **Tight IEEE-754 Numerics:** e.g., `nbody` (`f64` loops, `sqrt`, register pressure).
2. **Dense Linear Algebra & Auto-Vectorization:** e.g., `spectral_norm`, `matmul` / `GEMV` (SIMD, FMA, cache locality).
3. **Allocation, Trees & Memory Management:** e.g., `binary_trees` (millions of short-lived heap nodes stressing RC/GC/slab reuse).
4. **Branching, SIMD & Bit-Packing:** e.g., `mandelbrot` (escape-time loops, bit packing).
5. **Combinatorics & Small-Array Mutation:** e.g., `fannkuch_redux` (prefix reversals, branch prediction, in-place array updates / COW elision).
6. **Hashing, Strings & Sorting:** e.g., `word_freq_hash` (ASCII/UTF-8 tokenization, hash tables, top-K sorting).
7. **State Machines, Parsing & Switch/LUT Dispatch:** e.g., `json_escape_scan`, binary wire codecs (`protobuf`), regex/log parsers.
8. **Sparse Graphs & Priority Queues:** e.g., `graph_dijkstra` (CSR graphs, binary heap, indirect indexing).
9. **Dynamic Programming & Recurrences:** e.g., `levenshtein_dp` (row reuse, bounds-check elision, cache access patterns).
10. **Startup & Syscall Latency:** e.g., `hello_world` (cold process launch, minimal write, exit).
11. **Language-Strength & Macro Workloads:** AST evaluators/interpreters, closure pipelines, BigInt/rational math, autodiff/ML training (`microgpt`), multi-protocol networking/DB, Futamura specialization / partial evaluation challenges, and **the compiler compiling itself**!

### 7.2 Fairness & Measurement Discipline
- **Idiomatic Bare-Metal C Baseline:** Compile C with full standard release flags (e.g., `gcc -O3 -march=native -flto -std=c11` — and match floating-point contraction rules such as `-ffp-contract=off` when comparing strict IEEE-754 modes). Never handicap C!
- **Idiomatic Target-Language Code:** Write clean, idiomatic code in the target language (no inline assembly cheats or disabled safety checks unless explicitly marked as an unsafe tier).
- **100% Bit-Identical Output Parity:** Assert exact byte-for-byte (`SHA-256`) stdout parity across:
  - C `-O3` reference
  - Target language AOT `-O3`
  - Target language AOT `-O0`
  - Target language JIT / Interpreter (also benchmark the interpreter/JIT separately so you track interpreter overhead and memory!)
- **Unloaded, Pinned-Core Hardware-PMU Measurement:**
  - Run on an idle machine (no concurrent heavy builds/workers!), pinned to an isolated core (`taskset -c 0`), interleaving C and target-language trials to cancel thermal drift.
  - Report multi-sample **median and IQR** (never cherry-pick single min runs without dispersion).
  - Measure ALL 5 metrics for every benchmark:
    1. **Compile Time** (clean build AND warm incremental build).
    2. **Compiled Binary Size** (stripped standalone executable bytes).
    3. **Wall-Clock Runtime** (`1C` AND `1C -> NC` if parallel; plus cold vs. warm JIT, plus interpreter runtime).
    4. **Peak RSS** (`/usr/bin/time -v` Maximum resident set size, on both AOT and interpreter).
    5. **Hardware PMU Counters** (`instructions:u`, `cycles:u`, `IPC`, `branch-misses:u`, `cache-misses:u` via `perf stat`).
- **Memory-Safety Gate on Benchmarks:** Run every benchmark (both AOT binary and interpreter) on its smoke input under **Valgrind `0/0`** (`--leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all --error-exitcode=99`).

---

## 8. Phase 8 — Bottom-Up Disassembly Validation: Direct LLM Audit & Comparison vs. Established C Compiler

When verifying codegen correctness and performance, **never guess from source alone**. Inspect the emitted machine instructions directly across a broad corpus of unit tests and benchmarks using **both** direct LLM auditing and side-by-side comparison against an established C compiler (`gcc`/`clang -O3`).

### 8.1 Direct LLM Inspection & Correctness Audit of Emitted Disassembly
Disassemble compiled outputs across all supported ISAs (`objdump -d -M intel`, `llvm-objdump -d`, `readelf -r -S`, `otool -tV`, `wasm-objdump -d`, `spirv-dis`, `cuobjdump`, or reverse-engineering tools) and have an LLM directly read and audit the emitted machine instructions for:
- **Semantic & Numeric Correctness:** Exact signed vs. unsigned branches/shifts, Euclidean vs. truncating `div`/`mod` sequences, overflow/BigInt tag checks, strict IEEE-754 `NaN`/`-0.0`/FMA instructions (never silently split or reassociated).
- **ABI & Calling-Convention Integrity:** Prologue/epilogue symmetry, 16-byte stack alignment before calls, Win64 32-byte shadow space & `xmm6..15` saves, AAPCS64 HFA `d0..d3` & `LR` (`x30`) preservation, RV64 `ra` & caller-saved FPR preservation, stack probing (`__chkstk` / `___chkstk_darwin`) on frames `> 4 KiB`.
- **Exception / Error / Trap & Constant-Time Paths:** Clean unwinding without register/RC corruption, zero secret-dependent branches or table lookups, and full scrubbing of secret registers and stack spill slots on constant-time function exits.
- **Codegen Hygiene:** Zero unreachable dead stubs, redundant move chains (`mov rax, rax`), repeated reloads of loop-invariant constants, broken branch targets, or unreferenced relocations.

### 8.2 Side-by-Side Disassembly Comparison vs. Established C Compiler (`gcc`/`clang -O3`)
For every benchmark and representative micro-kernel (especially any workload where `target / C > 1.05x` in wall time, cycles, retired instructions, or binary size):
1. Disassemble the hottest function(s) of **both** the established C compiler's `-O3` binary (`gcc` / `clang`) and your language's binary side-by-side for the **exact same problem**.
2. Count instructions per inner-loop iteration and categorize every single extra instruction your language emits that the C compiler does not:
   - **Unexpected Boxing / Tagging:** Tagged words, heap-allocated scalars/tuples/records, or slow-path BigInt/overflow checks inside provably bounded loops.
   - **Redundant Bounds Checks & Tag Checks:** Array bounds checks or container-kind checks not hoisted out of loops (LICM) or eliminated via range proofs.
   - **Redundant RC / GC Barriers:** Unnecessary `dup`/`drop`, atomic RMWs on thread-local values, or missed `RC == 1` in-place reuse / COW downgrades (e.g., an extra retain causing `RC == 2` cloning on every array `.set()`!).
   - **Register Pressure & Spills:** Excess stack loads/stores in the inner loop caused by weak register allocation, poor live-range splitting, or unnecessary caller-save spills around cold paths.
   - **Missed Scalar / Loop Optimizations:** Unhoisted invariants (LICM), missing strength reduction (expensive `idiv` instead of magic multiply/shift), missed inlining, missed SROA (aggregate fields kept in memory instead of registers), missed CSE/GVN/DCE, missed jump-threading or switch LUT generation.
   - **Missed Vectorization & Hardware Instructions:** Scalar loops where C uses AVX2/AVX-512/NEON/RVV/SIMD128; software loops/calls where hardware `vsqrtsd`/`roundsd`/`popcnt`/`lzcnt`/`tzcnt`/`fma` exist; slow runtime library calls (`exp`/`log`/`sin`) instead of inline/fast paths.
   - **Cold-Path Placement & Branch Prediction:** Cold trap/overflow/error handlers inline in the hot loop body polluting I-cache instead of outlined to `.text.cold`.
3. **Close the Loop Back to Top-Down:** Trace each disassembly gap back to the exact top-down stage (lowering, optimization pass, peephole, or register allocator) using §3.1 stage dumps, fix the **root-cause compiler pass** (never hand-hack the benchmark source to hide a compiler weakness!), add a regression test verifying the improved instruction pattern or PMU ratio, and re-disassemble side-by-side against C to confirm the extra instructions vanished.

---

## 9. Phase 9 — Soundness, Memory/Runtime Safety, Crash Prevention & Valgrind Verification

Whether a language is **safe-by-design** (enforcing safety statically via ownership/borrowing/regions/types/bounds/effects or dynamically via RC/GC/runtime checks) OR exposes **explicit `unsafe`/manual memory constructs**, **every safety mechanism implemented in the compiler, interpreter, runtime, and standard library MUST be adversarially probed and proved sound, and every unsafe area MUST be completely inventoried and hardened**.

Adopt an **exploit-researcher mindset**: deliberately try to construct pure "safe" user programs (and corner-case stdlib/FFI calls) that trigger use-after-free, uninitialized reads, null/invalid dereferences, out-of-bounds/unowned memory access, type confusion, unhandled exceptions, or `SIGSEGV`/`SIGBUS`/`SIGFPE`/`SIGILL`. **Any** safe-code reproducer that causes UB, memory corruption, unintended memory disclosure, or an ungraceful hardware crash is an automatic **P0 soundness defect** requiring a focused fork PR with a Red-Then-Green test (§0.1).

### 9.1 Adversarial Soundness & Safety Probing Matrix (Nine Mandatory Classes)
Build and execute dedicated corner-case exploit/soundness test suites probing **all nine** safety dimensions across the compiler, optimizer (`-O0` AND `-O3`), interpreter/JIT, runtime, and standard library:

1. **Temporal Memory Safety — Zero Use-After-Free (UAF), Double-Free & Dangling References:**
   - **Reference-Counting / In-Place Reuse Elision Hazards:** Probe every place where an optimizer inserts, moves, or elides retain/release or reuses an `RC == 1` buffer in-place:
     * Borrowing a slice, field, or element from a parent container that is simultaneously dropped, overwritten, resized, or COW-cloned in the same expression/loop (`xs = xs.set(i, xs[j])`, `s = s ++ s`, `xs.extend(xs)`, `m = m.set(k, m[k])`).
     * Reentrant callbacks / closures / iterators mutating a container while holding a live element/key reference or slice view into it.
     * Early `return`, `break`, `continue`, `match` guards, short-circuit `&&`/`||`, and exception/error unwind paths either prematurely dropping a live value (**UAF**) or dropping the same slot twice (**double-free**).
     * Closures capturing heap values (strings, arrays, structs, BigInts) across nested calls, loops, and returned closures—verifying neither premature drop inside helper functions nor missing retain on capture.
     * **Partial / In-Place-Stolen Aggregate Capture Into Outlined Closures:** Whenever an in-place functional-update optimization steals/zeroes fields from a unique parent record/struct and binds the parent to a partial/unmaterialized aggregate while lowering field-update expressions, verify that **every** closure-lifting site inside the update RHS—not only explicit lambdas, but also auto-parallelized `for`/`loop` workers, specialization thunks, and annotated blocks—disables the partial-steal optimization, AND verify aggregate-to-word boxing helpers fail closed at compile time on partial aggregates rather than silently emitting `NULL` (`0`, instant `SIGSEGV`)!
   - **Stack-Frame Escape & Suspension Hazards:** Attempt to return, store in a heap container/global, or capture in a closure any reference, slice, or pointer to a local stack variable, loop-local buffer, or `alloca`/VLA; probe `async`/generator/`yield` state machines holding self-references or borrows across suspension points.
   - **GC & Compaction Hazards *(if GC-managed)*:** Stress GC triggering on *every* allocation site (`GC_STRESS=1`) to expose missing stack/register roots across safepoints, stale interior pointers invalidated by a moving/compacting collector, missing write/read barriers during incremental/generational marking causing live objects to be swept, and finalizer resurrection.
   - **Slab / Arena / Freelist Integrity:** Probe freeing an already-freed block, freeing a static/immortal/rodata constant, freeing an interior pointer, slab-class edge sizes, and cross-thread ABA freelist corruption.
   - **Opaque Handle & Post-Destroy Lifecycle Safety (Ban Raw-Pointer Handles):** Never expose raw heap or page pointers directly as user-visible opaque handles for actors, tasks, channels, timers, sockets, arenas, or other runtime resources. Calling any operation (`send`/`recv`/`poll`/`cancel`/`close`) after `stop`/`close`/`destroy` frees the backing object immediately causes a **use-after-free** (or silent cross-object corruption when the freed memory is recycled). Represent opaque runtime handles via a **generational handle table** (`(generation, slot_index)` with monotonic non-zero generations), reject stale or unknown handles fail-closed, and release the handle table's own backing storage when live count drops to zero so exit leak checks stay `0/0`. Explicitly test post-destroy operations and double-destroy under Valgrind `0/0`.
   - **Tagged-Word / NaN-Box / Pointer-Tag Aliasing:** Feed exact reserved heap/BigInt/object/closure tag bit patterns as ordinary user integers, floats, bitwise outputs, shifts, and compile-time constants—proving user data can NEVER be mistaken for a live heap pointer and dereferenced or freed!
   - **Embedded / Secondary-Target Runtime RC Parity (Borrowed Getters, Big-Object Metadata & Overwrite Drops):** Whenever a compiler emits a separate embedded runtime for freestanding or sandboxed targets (e.g., WebAssembly linear memory, MCU, or minimal cross-target stubs), audit every RC/lifetime invariant against the primary native runtime: borrowed getters (`*_borrowed`) MUST NOT retain (`rc += 1`) the returned value when the caller never drops it; large-object allocators accepting trailing pointer-bitmap metadata MUST allocate and copy the trailing bitmap read by the destructor; and in-place container overwrite paths (e.g., map/dictionary update on an existing key) MUST release the displaced old value/key. Enforce with a multi-hundred-cycle repeated-invocation linear-memory growth test asserting bounded/near-zero steady-state heap growth after warm-up!
   - **Static Global State-Table & TLS Offset-Collision Audit:** Whenever a freestanding or zero-CRT runtime packs independent subsystem state into a shared flat global buffer or TLS page using explicit byte offsets, enforce a single centralized offset registry or an automated static range-overlap check across **every** runtime module—silent offset collisions between two subsystems corrupt handles, locks, or counters only when both features execute in the same binary!

2. **Spatial Memory Safety — Zero Out-of-Bounds (OOB) Access & Zero Reading Unintended/Unowned Memory:**
   - **Boundary Indexing & Slicing:** Probe arrays, slices, strings, byte buffers, bitsets, bit-packed/dense arrays, ring buffers, hash tables, and matrices at: `len == 0`, `idx == -1`, `idx == INT_MIN`, `idx == len`, `idx == len + 1`, `idx == cap`, `idx == INT_MAX`, `idx == UINT64_MAX`, `start > end`, negative `len`, and empty slices at `end == len`.
   - **Integer Overflow in Index, Offset, Slice & Allocation-Size Math:**
     * `start + count` wrapping past `2^63` or `2^64` so `start + count <= buf.len` spuriously passes a naive bounds check!
     * `n * elem_size + header_size` overflowing during container/string/buffer allocation (allocating a tiny buffer then copying `n` elements into unowned heap memory!).
     * Signed/unsigned width mismatches (negative `i32` zero-extended to huge `u64`, or huge `u64` truncated to small positive `i32` bypassing bounds checks).
   - **Unsound Bounds-Check Elimination (BCE) & Range Proofs:** Try to trick BCE into deleting a needed bounds check via:
     * Block-dominated (not edge-dominated) branch facts, loop-induction wraparound (`i = i + 1` crossing `INT_MAX`), unproved preconditions/invariants, or a container resized/shrunk via an alias or function call between the length check and the access!
   - **SIMD / Vectorized & Strided Over-Reads / Over-Writes:** Place arrays right at the end of a page next to a `PROT_NONE` guard page and test SIMD/vectorized loops on uneven lengths (`N = 0, 1, W-1, W, W+1`), packed narrow types (`bool`, `u8`, `f16`, `f32`, bit-packed widths straddling 64-bit word boundaries — requiring a `+1` guard word!), and flat-to-persistent-tree COW transitions where a SIMD fast-path might wrongly assume contiguous flat memory!
   - **UTF-8, C-String, Character-vs-Byte Cursor & Binary/Wire-Codec Over-Reads:** Test truncated 2/3/4-byte UTF-8 sequences at the exact end of a buffer (next byte unmapped `PROT_NONE`), non-NUL-terminated buffers and interior NUL bytes crossing C FFI, and adversarial binary/TLV/JSON/SQL/Parquet/Arrow payloads with forged lengths (`len = 0xFFFFFFFF`, `offset + len` overflow) trying to read past the buffer into adjacent heap memory. Never mix Unicode character/codepoint lengths with UTF-8 byte offsets when slicing strings, advancing lexer/parser/formatter cursors, or computing `Content-Length` wire-protocol headers—test multi-byte UTF-8 payloads (accented Latin, CJK, 4-byte emoji) across every parser, formatter, path/string utility, and JSON-RPC/LSP/MCP framer!
   - **No Reading Unintended / Unowned / Stale Memory (Information Disclosure):** Verify struct padding bytes, freed/reused slab slots (which may contain prior secrets or heap pointers!), and over-allocated buffer capacity beyond `len` are NEVER observable from safe code, serialized to disk/network, or compared by raw `memcmp`!

3. **Initialization Safety — Zero Use of Uninitialized Memory:**
   - **Control-Flow Definite Assignment:** Probe partially initialized local variables, out-parameters, and struct/record fields across every control-flow diamond (`if`/`else`, `match`, loops with 0 iterations, `break`/`continue`, short-circuit `&&`/`||`).
   - **Partial-Construction Unwind Hazards:** Trigger an error/exception/panic *midway* through constructing a struct, tuple, array, or closure environment; verify destructors/RC-drops ONLY run on the already-initialized prefix—never calling `drop`/`free` on uninitialized stack/heap slots (**instant SIGSEGV**!).
   - **Heap, Stack & Syscall-Buffer Poisoning:** In debug/sanitizer builds, poison all uninitialized heap/slab allocations (`0xAA`/`0xDE` + `VALGRIND_MAKE_MEM_UNDEFINED`) and stack frames; test every OS syscall wrapper (`read`, `recv`, `readlink`, `stat`, `getrandom`) when the OS returns fewer bytes than the buffer capacity so trailing unwritten bytes are never read or leaked into strings/slices!
   - **Register/Upper-Lane & Padding Hygiene:** Verify narrow loads (`u8`/`u16`/`u32`) properly zero/sign-extend into full 64-bit registers before comparisons or bit operations, and verify `memcmp`/hashing never reads uninitialized struct padding bytes.

4. **Null, Sentinel & Invalid-Pointer Dereference Safety:**
   - **Null & Optional Unwrapping:** Probe every nullable/`Option`/empty-variant path, FFI calls returning `NULL` (including on OOM or OS error), uninitialized lazy globals/TLS slots, and large field/index offsets from `NULL` (`NULL + 65536` bypassing page-0 fault!).
   - **Empty-Container Pointer Safety:** Ensure empty slices/arrays/strings never pass `NULL` (or an unmapped sentinel) to `memcpy`/`memmove`/`memcmp`/FFI functions that treat `NULL` as UB even when `len == 0`.
   - **Alignment, Virtual-Address Width & Canonical-Address Safety:** Test unaligned buffers/slices passed to aligned SIMD loads (`movaps`/`vmovdqa`) or strict-alignment ISAs (ARM64/RV64) and non-canonical 64-bit pointers; verify indirect-call targets, closure code pointers, and vtables cannot be forged or corrupted. **Never hardcode a 47-bit userspace pointer ceiling (`1 << 47`)** in runtime heap probes, tag discriminators, or GC/RC pointer filters—modern 64-bit Linux ARM64 (`TASK_SIZE = 1 << 48`) maps `mmap` allocations at `0x0000_FFFF_...` (`>= 1 << 47`), and 52-bit ARM64 LVA / 57-bit x86-64 LA57 / Sv57 RISC-V map even higher; user-mode emulators often allocate low addresses (`0x0000_4000_...`) and completely hide this bug until real hardware! Always use at least a 56-bit ceiling (`1 << 56`, strictly below high-byte tagged pointers and negative kernel addresses) and test 48/52/56-bit address shapes explicitly.

5. **Type Safety, Physical-Representation Soundness & Discriminant Integrity:**
   - **Single-Source Physical-Representation Law (Compiler-to-Runtime Boundary Soundness):**
     Lifetime/RC/GC audits alone will NOT catch **type-representation mismatches** between lowering optimizations and runtime-dispatched boundaries. Whenever one compiler pass changes a type's physical representation—such as **single-field struct scalarization / newtype unboxing**, **zero-sized type (ZST) erasure**, **boxed vs. unboxed `i128`/`u128`**, **raw machine `u64` vs. tagged arbitrary-precision integers**, **niche-packed optionals**, or **per-element tuple tag bitmasks**—while *another* pass inspects only the surface type (without the resolved module layout table) to emit a runtime map/set key-kind, RC/GC pointer bitmap, equality/hash/sort tag, closure argument/return ABI word, or serializer descriptor, the runtime dereferences a bare scalar integer as a heap pointer (`SIGSEGV`) or frees a non-pointer word!
     * **Architectural Rule:** Route **every** runtime key/value kind tag, RC/GC pointer bitmap, closure/HOF slot conversion, structural equality/hash/order dispatcher, and codec/serializer through **one canonical layout-aware query** (`PhysicalRep(LayoutEnv, Type)`). Audit and ban every surface-type-only boundary helper that lacks access to struct layouts, scalarization/unboxing decisions, and type-alias expansion, and **never duplicate scalarization/unboxing eligibility predicates across lowering and ownership/RC passes** (if one copy excludes generic, codec, or annotated structs while the other copy forgets to, single-field structs silently leak or UAF inside containers!).
     * **Mandatory Physical-Representation × Runtime-Boundary Cross-Product Matrix:** Systematically construct an adversarial test matrix crossing **every lowered physical representation** — zero-field structs, single-field scalarized structs (`int`, `u64`, `i32`, `bool`, and type aliases to them), single-field heap-pointer structs, multi-field boxed vs. unboxed structs, nested scalarized-inside-boxed structs, every integer width (`i8..u128`) + small & multi-limb BigInt, every float width, tuples (including tuples containing tagged unions passed as a single payload argument to a sum-type constructor), bare/payload sum-type variants, and stored function values of mismatched numeric widths — against **every polymorphic or runtime-dispatched boundary**: map/dictionary keys & values (literal, insert, get, overwrite, remove, index, `in`, `==`, `join`, `group`, `remap`), set elements, list/array operations & mixed-width `==`, closures & higher-order functions (`map`/`filter`/`fold`/`reduce`/`sort`/`group`), structural equality/ordering/hashing, text/wire/persistent serialization, pattern matching, type tests, and FFI/dynlib boundaries. Verify every valid cell produces exact results at both `-O0` and `-O3` under Valgrind `0/0` and strict runtime checks, and every incompatible function-representation cast is rejected fail-closed at compile time!
   - **Container & Algebraic Builtin Method Argument-Tag Verification:** Never extract a raw heap/payload pointer word from a receiver or argument inside collection or algebraic builtin lowering (e.g., set/map `union`/`intersect`/`diff`/`merge`, container joins, or structural comparators) without statically verifying **both** the receiver and every argument's container type tag—failing closed at compile time when an incompatible container kind (such as a flat array or list) is passed where a set, tree, or map is required. For dynamically typed or polymorphic union operands whose concrete container tag is resolved at runtime, pair static checking with an **`O(1)` runtime object-header tag fail-closed guard** before dereferencing any payload field, preventing silent reinterpretation of a flat array header or element word as a tree-node or map-bucket pointer (`SIGSEGV`). Include explicit negative controls testing mismatched container arguments across both static checking and dynamic/union dispatch.
   - **Variant / Sum-Type Tag Confusion:** Probe multi-variant ADTs mixing zero-payload, scalar-payload, tuple-payload (especially a tuple whose slot 0 is itself a tagged union, where a per-slot tag bitmask can wrongly wrap the whole tuple!), and heap-pointer-payload variants (including same-tag / different-arity constructors and niche-optimized `Option<NonNull>` / `Result` layouts) to ensure no codegen, match, or optimizer pass can misread a scalar as a pointer or corrupt the discriminant!
   - **Generic & Variance Soundness:** Probe monomorphization cache collisions (`List<i32>` vs `List<u32>`, `Map<int, Str>` vs `Map<Str, int>`), recursive generic types, higher-ranked lifetimes, and mutable-container variance (ensuring a covariant view can never write a supertype/wrong-type element into a typed buffer!).
   - **Zero-Sized Types (ZSTs) & Extreme Layouts:** Test `[()]`, `struct Empty {}`, 1-byte structs, huge `> 4 KiB` structs, `align(64)` over-aligned structs, and cross-dylib/FFI ABI layout hashes/metadata so mismatched struct layouts fail closed instead of causing silent field-offset type confusion!
   - **Validity Invariants:** Prove safe code (and deserializers/FFI) cannot fabricate invalid `bool` (`!= 0, 1`), invalid enum/sum discriminants, invalid UTF-8 inside UTF-8 string types, or invalid range-refined integers (`int[1..=10]` holding `0`).

6. **Unhandled Exceptions, Unwinding & Structural-Invariant Safety:**
   - **Zero Escaping / Swallowed Errors:** Probe checked errors, `Result` returns, and exceptions raised inside deeply nested expressions, higher-order callbacks, closures, iterators, dynamic dispatch, and concurrent tasks—verifying none can be silently dropped, leave uninitialized return registers, or unwind across incompatible `extern "C"`/FFI frames!
   - **Mid-Mutation Invariant Safety:** Raise an error/panic inside a user comparator, hash function, closure, or allocator midway through `sort`, `map.insert`, `vec.extend`, or `struct` update—verifying the container remains structurally valid so subsequent reads or teardown destructors NEVER dereference dangling/uninitialized slots!
   - **Double-Fault / Destructor-Error Safety:** Probe raising an error or panicking inside a `defer`/`Drop`/`finally`/abort cleanup handler—must handle deterministically without skipping outer cleanups or corrupting the stack.

7. **Stack, Hardware-Trap & OS-Level Crash (`SIGSEGV`/`SIGBUS`/`SIGFPE`/`SIGILL`) Prevention:**
   - **Stack Overflow & Stack Probing (`> 4 KiB` Frames):** Test functions with stack frames of `4 KiB`, `16 KiB`, `64 KiB`, and `1 MiB` plus unbounded recursion to verify mandatory stack-probing loops (`__chkstk` / `___chkstk_darwin` / explicit page touch every `4 KiB`) so large frames NEVER jump past the OS guard page into unowned memory (stack clash)!
   - **Stack Alignment & Red-Zone Discipline:** Verify 16-byte stack alignment before every `call` (including from runtime trampolines, signal handlers, thread entrypoints, and cold stubs) so SIMD instructions inside callees never `SIGSEGV`, and verify SysV 128-byte red-zone safety.
   - **Zero Unguarded `SIGFPE` / `SIGILL` / `SIGBUS`:**
     * Explicitly test `INT_MIN / -1`, `INT_MIN % -1`, `x / 0`, and `x % 0` across every width (`i8..i128`, `u8..u128`, BigInt) and every backend (x86-64 `idiv` traps with `SIGFPE` unless explicitly guarded!).
     * Verify CPU-feature gating before executing AVX2/AVX-512/FMA/BMI2/NEON-crypto/RVV instructions (preventing `SIGILL` on older CPUs), verify every non-returning control-flow path ends with a clean trap (never falling through into adjacent code!), and verify CET `endbr64` / ARM64 `BTI` landing pads on indirect calls.
     * Verify `W^X` protection (`PROT_READ|PROT_WRITE` never simultaneous with `PROT_EXEC`; JIT transitions strictly `RW -> RX`; GOT/RELRO transitions strictly `RW -> RO`) and never writing to read-only `.rodata` (`SIGSEGV`) or accessing truncated `mmap` regions (`SIGBUS`).
   - **OOM & Resource-Exhaustion Containment:** Run tests under artificial memory/fd caps (`ulimit -v`, `ulimit -n`, or fault-injecting allocator) to prove allocation failure returns a clean error or deterministic abort—NEVER dereferencing `NULL` or corrupting allocator lists!

8. **Concurrent Memory Safety (No Data Races, No Torn Unions/Slices, Weak-Memory Soundness):**
   - Probe concurrent access to shared containers, atomic RC transitions, global runtime state (verifying true TLS!), and multi-word values (fat slices `(ptr, len)`, tagged unions `(tag, payload)`, trait objects `(data, vtable)`—a data race tearing `ptr` and `len` breaks spatial memory safety instantly!).
   - Audit acquire/release/seq-cst memory orderings explicitly on **weakly ordered ISAs (ARM64, RISC-V)**, not just x86-64 TSO!

9. **Explicit Audit & Contained Hardening of Every Unsafe Surface, FFI & Raw Escape Hatch:**
   - **Complete Unsafe Inventory:** Mechanically enumerate **every** `unsafe` block/function, raw pointer cast/arithmetic, unchecked indexing/transmute, FFI/extern binding, inline assembly, and raw machine-code emitter across the compiler, runtime, and standard library.
   - **Minimality, Invariant Documentation & Safe-Wrapper Soundness:** For each unsafe island:
     * Verify it cannot be replaced with safe code without unacceptable cost.
     * Require explicit comments stating every precondition relied upon and why the wrapper preserves safety for *all* possible safe-code inputs (including hostile/malformed inputs, zero lengths, `NaN`, reentrant callbacks, and panics!).
     * Write targeted adversarial unit tests specifically attacking the wrapper's boundary preconditions to prove safe callers cannot induce UB through it.

### 9.2 Instrument Custom Allocators with Valgrind Client Requests
Standard `valgrind --leak-check=full` is **blind** to use-after-frees, out-of-bounds slab writes, uninitialized reads, and leaks inside custom bump/slab/arena/GC/RC allocators that acquire big pages via `mmap` or `malloc`!
- Add a compile-time or runtime instrumentation mode embedding `<valgrind/valgrind.h>` + `<valgrind/memcheck.h>` client requests (or raw architecture magic-trap sequences for standalone runtimes):
  - `VALGRIND_MALLOCLIKE_BLOCK(ptr, size, rzB, is_zeroed)` on every slab/arena object allocation.
  - `VALGRIND_FREELIKE_BLOCK(ptr, rzB)` when an object is freed or returned to a freelist.
  - `VALGRIND_MAKE_MEM_NOACCESS(ptr, size)` on redzones, guard margins, and freed freelist slots (catches slab UAF & intra-slab buffer overflows immediately!).
  - `VALGRIND_MAKE_MEM_UNDEFINED(ptr, size)` on freshly allocated uninitialized payloads (catches uninitialized reads!).
  - `VALGRIND_CREATE_MEMPOOL` / `VALGRIND_MEMPOOL_ALLOC` / `VALGRIND_MEMPOOL_FREE` for region/bump arenas.
- **Negative Controls (Mandatory):** Plant a deliberate 1-byte slab OOB write, a 1-byte slab OOB read, a slab UAF, an uninitialized-payload read, and a 1-object leak; confirm Valgrind with your client-request hooks **catches all five** (`exit 99`).
- **Compiler-Driver vs. Script Linker-Flag Parity:** Whenever allocator interposition, page pooling, or Valgrind client-request wrappers depend on linker flags (e.g., `--wrap=<sym>`, special startup objects, or runtime archive order), verify **every** link path—the compiler's internal build/run driver, cross-compiler driver, bootstrap/release scripts, and test runner—passes the **exact same** flags. Always execute Valgrind `0/0` checks against binaries built and linked **directly by the shipped compiler CLI**, never solely via manual linker invocations!

### 9.3 Strict Debug Runtime Verification Mode & Guard-Page Mode
Build an opt-in strict debug runtime mode enabled across all test runs:
- **Object Header Magic Cookies & Type Tags:** Validate header magic, object kind, and `rc > 0` on every dereference, `retain`/`dup`, `release`/`drop`, and container op.
- **Memory Poisoning:** Fill newly allocated uninitialized memory with a recognizable pattern (`0xAA`) and freed memory with a dead pattern (`0xDE`) so UAF and uninitialized reads fail deterministically and visibly.
- **Bounds & Invariant Checks:** Assert every internal slice/array/map/string index, capacity invariant, and UTF-8 invariant.
- **Zero-Live-Objects Exit Assertion:** At clean process exit (for RC/manual/region runtimes), assert zero live objects and zero live heap bytes remain—catching subtle leaks that process teardown would otherwise hide!
- **Guard-Page Trap Mode (Electric-Fence / Page-Heap Style):** Provide an opt-in debug mode placing each allocation flush against a trailing (or leading) `mprotect(..., PROT_NONE)` page and marking freed pages `PROT_NONE`—turning silent 1-byte overreads/overwrites, SIMD tail overruns, and UAFs into instant deterministic `SIGSEGV`s!

### 9.4 Run the ENTIRE Test Suite, Safety Exploit Suite AND Benchmark Suite Under Valgrind & Sanitizers
- Run every unit test, soundness/safety exploit test, stdlib test, compiler self-test, AND **every benchmark program (both compiled AOT executables AND the interpreter/VM!)** under:
  ```bash
  valgrind --leak-check=full --show-leak-kinds=all --errors-for-leak-kinds=all \
           --track-origins=yes --error-exitcode=99 <binary> <args>
  ```
- Requirement: **`0 errors from 0 contexts` and `0 bytes definitely/indirectly/possibly/still-reachable leaked` (`0/0`)**.
- On C/C++/Rust host compilers, runtimes, or FFI layers, also run **ASan + UBSan + LSan**, **MSan** (specifically catches uninitialized memory reads at near-native speed!), and **TSan** across the full suite.

### 9.5 Mandatory Compiler IR Ownership, Representation & Safety Verifiers
- **IR Ownership / Lifetime Verifier:** Write a mandatory fail-closed pre-codegen verifier checking linear ownership conservation (`Owned`/`Borrowed`/`Moved`/`Dead`), initialization-before-use, and unwind-path cleanup consistency across every CFG edge and phi node before codegen.
- **IR Physical-Representation Boundary Verifier:** Verify before codegen that every runtime-helper call's passed type-tag, key/value kind constant, closure ABI word, and RC/GC pointer bitmap provably agrees with the resolved `PhysicalRep(LayoutEnv, Type)` of the corresponding operand—making scalar-as-pointer or pointer-as-scalar type confusion structurally unrepresentable at the compiler-to-runtime boundary.
- **FFI & Callback Boundary Checks:** Verify caller-owned vs. callee-borrowed conventions on every FFI export/import boundary; ensure exported runtime helpers never drop caller-borrowed arguments or retain dangling pointers to transient caller buffers.

---

## 10. Phase 10 — Cross-Backend Feature-Completeness, Target ABIs, Linkers & Bootstrap Integrity

Emitting an object file without executing it on the target ISA/OS hides catastrophic ABI, relocation, and linker bugs. Whenever a compiler ships more than one backend (e.g., x86-64, ARM64, RISC-V, WebAssembly, LLVM/Cranelift, GPU, MCU, bytecode/JIT), backend drift is one of the fastest ways silent miscompilations creep in.

### 10.1 Cross-Backend Feature-Completeness & Identical-Behavior Audit
Whenever multiple compiler backends exist, **carefully compare EVERY backend side-by-side against the canonical IR / language specification and against every other backend** to prove they are **exactly feature-complete** and produce code with **identical observable behavior** on every target platform:
- **IR Opcode, Annotation/Flag, Type & Intrinsic Parity Matrix:** Build a complete table of every IR opcode, **IR instruction annotation/flag/immediate tag** (such as fast-path guard flags on runtime RC/memory helpers that a build or linker rewrites to break mutual recursion inside runtime internals!), primitive width (`i8..i128`, `u8..u128`, `f16..f128`), checked/overflow/BigInt op, bitwise/shift/div/mod op, SIMD vector op, tail call (including stack-overflowing argument counts `> reg_arg_count`!), closure/indirect call, FFI call, exception/error path, atomic/fence, and semantic annotation (constant-time, fast-math, strict FMA) across **all** backends.
  - Zero silent drops, zero unimplemented opcodes or ignored instruction annotations falling through to unguarded calls/no-ops/zeros (a single backend ignoring one runtime-guard flag causes infinite mutual recursion and stack overflow on every OS targeting that ISA!), and zero "naive bridge" fallbacks silently bypassing optimizations or machine verifiers on secondary targets!
  - If a target hardware class genuinely lacks a capability (e.g., GPU lacking host syscalls or MCU lacking virtual memory), it MUST fail closed with an explicit compile-time diagnostic—never silently emit wrong or stubbed code.
- **Optimization & Correctness Bugfix Lockstep:** Audit every bug fix and semantic rule landed on the primary backend (e.g., Euclidean `div`/`mod`, BigInt tag checks, `NaN`/`-0.0` `min`/`max`, strict FMA preservation, unsigned comparisons, stack probing, constant-time wiping) to verify the exact same fix is applied across *every* secondary backend.
- **Zero Immortalization / Deliberate-Leak Workarounds on Secondary Backends:** Never "fix" use-after-free or uncertain dynamic ownership on a secondary backend (such as 32-bit WebAssembly linear memory) by permanently biasing refcounts (`rc += 2^40` / sentinel pinning) or returning `0` from dynamic ownership-flag queries! Any such shortcut turns single-shot correctness tests green while causing unbounded linear memory leaks in long-lived instances (such as browser playgrounds, WASI daemons, or embedded runtimes). Always verify **steady-state bounded memory growth across hundreds of repeated API call cycles** on every target backend, and share the exact same live-object header mark predicate across primary and secondary runtimes so dynamic containers properly own and reclaim their elements everywhere.
- **Identical Cross-Platform Execution Suite:** Compile the **exact same comprehensive semantic + corner-case + numeric + benchmark test suite** through *every* backend, run each emitted artifact on its target platform (native runner, QEMU user/system emulation, Wasmtime, GPU/MCU simulator), and assert **bit-identical stdout, stderr, exit codes, IEEE-754 bit patterns, and error behavior** across every backend and OS!

### 10.2 Target ABI & Machine-Code Verification Checklist
Audit every supported ISA+OS combination (`x86_64-linux`, `x86_64-macos`, `x86_64-windows`, `aarch64-linux`, `aarch64-macos`, `aarch64-windows`, `riscv64-linux`, `wasm32-wasi`, `wasm32-standalone`, MCU, GPU):
- **Calling Conventions:**
  - *System V AMD64:* `rdi, rsi, rdx, rcx, r8, r9`, `xmm0..7`, 16-byte stack alignment before `call`, 128-byte red zone (disable in kernel/interrupts), `sret` hidden pointer, callee-saved `rbx, rbp, r12..r15`.
  - *Windows x64 (COFF):* `rcx, rdx, r8, r9`, `xmm0..3`, **mandatory 32-byte home/shadow space** allocated by caller, callee-saved **`xmm6..xmm15`** (upper/lower 128-bit!), **`__chkstk` stack probing** for frames `> 4 KiB`! Never allow fallback paths to emit SysV code into a Win64 `.obj`!
  - *AAPCS64 (Linux/macOS/Windows ARM64):* `x0..x7`, `v0..v7`, **Homogeneous Floating-Point Aggregates (HFA `d0..d3`/`s0..s3`)**, 16-byte `sp` alignment, `x18` platform register reserved on macOS/Windows, stack probing (`___chkstk_darwin` / `__chkstk`), save/restore `x30` (`LR`) in every non-leaf helper or trampoline (forgetting `LR` causes an instant infinite loop!).
  - *RISC-V LP64D:* `a0..a7`, `fa0..fa7`, 16-byte `sp` alignment, save `ra` across calls, preserve live caller-saved GPRs (`t0..t6`) AND FPRs (`ft0..ft11`) around runtime/cold-stub calls!
  - *WebAssembly:* Balanced operand stack on every block/branch/inline-opt path, valid `local` types, memory alignment, guarded `trunc` instructions against `NaN`/`±Inf`/overflow traps.
- **Microarchitectural Register-State, Flag & Parallel-Copy Peephole Hazards (Whole-Backend Propagation Law):**
  Audit every peephole, coalescing, CSE, load-forwarding, register-allocation, and scheduling pass against hardware ISA edge cases:
  - *Partial-Register & Upper-Lane Semantics:* On x86-64, scalar SSE register-register moves/ops (`movsd xmm, xmm`, `addsd`) **preserve** upper 64 bits `[127:64]`, whereas scalar memory loads (`movsd xmm, [mem]`) **zero** upper 64 bits—eliding a memory reload into a register move silently leaves garbage in the upper lane! Likewise, 32-bit GPR writes zero `[63:32]` while 8/16-bit writes preserve upper bits, and VEX/AVX-128 ops zero upper YMM/ZMM lanes while legacy SSE preserves them.
  - *Conditional Flag-Modification Traps:* On x86-64, variable-count shifts/rotates (`shl/shr/sar reg, cl`) leave `RFLAGS` **completely unchanged when `(cl & 63) == 0`** (never assume flags reflect the result!); `inc`/`dec` preserve `CF`; `lea` leaves all flags untouched; on ARM64 distinguish `add`/`sub` from `adds`/`subs`.
  - *Parallel-Copy Cycle Breaking & Spill-Copy Safety:* Verify register-allocator parallel-copy lowering preserves completed scratch destinations across cycle-breaking moves and never clobbers live values across 2-move spill-to-spill transfers.
  - *Whole-Backend Propagation Law:* Whenever a subtle ISA semantic hazard (such as upper-lane SSE clearing or variable-shift flags) is discovered in **one** backend pass, **immediately audit EVERY other pass in that backend** (CSE, copy-prop, load-forwarding, peephole, coalescing, scheduling) for the exact same assumption before closing the bug!
- **Native Static Linker & Relocation Completeness (ELF / Mach-O / PE / RISC-V / Wasm):**
  If the toolchain ships its own object writer or static/dynamic linker, audit:
  - *Iterative Archive Resolution & Error Propagation:* Resolve queued symbol references across archives iteratively until fixpoint (handling transitive and cyclic archive dependencies) and propagate every archive/symbol error fail-closed instead of dropping undefined references.
  - *Relocation-to-ISA Validation:* Reject any live relocation whose type/architecture mismatches the target output image ISA.
  - *Format-Specific Relocation Invariants:* Emit one PE base relocation per pointer slot (test under forced high ASLR base addresses!), resolve RISC-V PC-relative `AUIPC`+`LO12` pairs to one consistent symbol target, verify Mach-O architecture slices before bundling universal/platform packages, and implement section GC with `O(V + E)` relocation adjacency lists (never `O(V^2)` scans!).
  - *Object Relocation-Overflow (`NRELOC_OVFL`) Header/Table Pairing:* Whenever an object emitter writes a section header's relocation-count overflow sentinel (e.g., COFF `NumberOfRelocations == 0xFFFF` + `IMAGE_SCN_LNK_NRELOC_OVFL`), it MUST prepend the matching overflow-count relocation record (`VirtualAddress = nrel + 1, SymbolTableIndex = 0, Type = 0`) to that section's relocation table—verify **every** section (`.text`, `.pdata`, etc.) across **every** architecture backend, not only x86-64.
  - *Large-Binary Fixed-Range Branch & Thunk Limits Across Object Formats:* On fixed-range branch ISAs (such as ARM64 ±128 MiB `BL`/`B`), a single monolithic `.text` section exceeding ISA branch reach fails or fails to converge range-extension thunks in linkers that only insert thunks between distinct input sections (e.g., COFF `lld-link`) or exhaust default thunk slop margins (e.g., Mach-O `ld64.lld --slop_scale`). Partition `.text` cleanly on function boundaries into bounded sections (e.g., `<= 32 MiB` each) whenever code size exceeds threshold, pass required linker thunk-slop flags where needed, and test linking realistic large (`> 128 MiB` `.text`) executables across **every** supported OS/ISA!
- **Cross-OS Syscall, ABI Constant, Symbol-Suffix & Zero-CRT Startup Parity:**
  - *Linux `asm-generic` vs. Legacy x86-64 Syscalls:* Portable Linux runtimes MUST use universal `*at`/modern syscalls (`openat`, `renameat2`, `fchmodat`, `readlinkat`, `unlinkat`, `mkdirat`, `newfstatat`, `dup3`, `clone`, `ppoll`) and NEVER emit legacy x86-64-only syscall numbers (`rename`, `chmod`, `readlink`, `dup2`, `fork`, `poll`), which do not exist on `aarch64`/`riscv64` and silently alias unrelated syscalls if unmapped!
  - *Cross-OS Flag, Struct & Variadic ABI Translation (BSD/Darwin):* Never forward Linux bitmasks (`MAP_ANONYMOUS=0x20`, Linux `O_*` flags) or Linux `struct stat` layouts directly to Darwin/BSD (`MAP_ANON=0x1000`, Darwin `O_*`, 144-byte `__DARWIN_STRUCT_STAT64`); verify per-architecture symbol suffixes (x86-64 Darwin requires `_stat$INODE64`/`_fstat$INODE64`/`_lstat$INODE64`/`_fstatat$INODE64`, whereas ARM64 Darwin uses plain `_stat`/`_fstat`/`_lstat`/`_fstatat`) and Apple Silicon ARM64 variadic C ABI (variadic arguments after fixed parameters—e.g. `open`, `openat`, `fcntl`, `ioctl`—must be passed strictly on the stack, never in registers!).
  - *Windows Zero-CRT Startup, Process Spawning, Shell Quoting & OS Import-Table Parity:* Freestanding/zero-CRT Windows entry points (`mainCRTStartup`) receive no POSIX `(argc, argv, envp)`; they MUST parse `GetCommandLineA`/`W` per Win32 CRT quoting/backslash rules and query `GetEnvironmentVariableA`/`W` instead of reading null pointers, and any POSIX-style file/process bridge must maintain a thread-safe handle table mapping OS `HANDLE`s, error codes (`GetLastError() -> -errno`), and file attributes cleanly. Never rely on `fork`/`execve`/`waitpid`, `/tmp`, POSIX single-quote escaping (`'exe'`), or inline `VAR=1 cmd` syntax on Windows—provide a native `CreateProcessA` + `WaitForSingleObject` + `GetExitCodeProcess` path for subprocess execution, use `TEMP`/`TMP` + `.exe` + `set VAR=1&& "exe"` in native `test`/`run` runners, and mechanically verify **1-to-1 symbol parity** between every OS-layer foreign import, every platform `.tbd`/`.def` stub, and every in-memory linker OS-import allowlist (`libSystem`/`kernel32`/etc.) across all non-Linux targets!
  - *Zero Silent Alternate-ABI Lowerer & Post-Emit Verifier Bypasses (Pre- vs. Post-Verify Pass Ordering):* Whenever a backend provides a secondary/alternate-ABI or fast-path lowerer (e.g., a dedicated Win64 single-block lowerer alongside a primary SysV lowerer), it MUST obey the exact same register-allocator invariants—skipping stores for unallocated/dead vregs and rematerializing allocator-elided constants—and **every** emitted code unit from **every** lowering path (primary, fast-path, and ABI-wrapper) MUST pass through the exact same fail-closed post-emission machine-code decoder/verifier before object packing so invalid/trap sentinel bytes (`0x06`/`#UD`) can never silently ship into a cross-compiled executable. Never invoke post-verification byte-rewriting passes (such as multi-byte NOP sled compaction whose encodings are intentionally excluded from the canonical verifier decoder) *before* wrapping and verifying an adapted unit—always verify the complete pre-compaction unit first, then run post-verify compaction!
  - *ABI-Wrapper Indirect-Call Adaptation, Multi-Word Return (`sret`) Migration Parity & Loop-Liveness Frame-Size Audits:*
    * **Indirect Calls Through ABI Wrappers:** When adapting an internal calling-convention body (e.g., SysV) to a target ABI (e.g., Win64) by patching direct-call relocations to outbound thunks, **never leave `call_indirect` / `tail_call_indirect` (`call/jmp *%reg`, which carry no relocations!) unwrapped**—every closure or function-pointer call will enter the wrapped target with mismatched argument registers and zero shadow space (`SIGSEGV`). Rewrite indirect calls before lowering (or emit dedicated register-call outbound thunks) and assert zero bare internal-ABI indirect jumps in disassembled target objects.
    * **Runtime ABI Migration Parity (`sret` vs. Register-Pair Returns):** Whenever runtime helpers migrate from a host C compiler (which returns 16-byte structs via hidden `sret` pointer in `rcx` on Win64) to self-hosted native code (which returns 16-byte pairs directly in registers), audit and retire **every** caller-side `sret` symbol table and helper-arity table (e.g., 3-argument comparison helpers) so callers never shift arguments right by one and pass an uninitialized stack address as `arg1` into a native callee!
    * **Cross-Backend Stack-Frame Blowup & Loop-Liveness Audits:** Never use a monotonic prefix-max of loop back-edges (`max_{h <= b} loop_end[h]`) to extend live intervals in a secondary backend's register allocator—doing so extends every short-lived temporary defined *inside* a loop body all the way to the loop back-edge, defeating spill-slot reuse and inflating stack frames by `10x–40x` (triggering stack overflows on deep recursion!). Always query a closed range-max tree strictly over `[def_blk + 1, use_blk]` (or `[def_blk, use_blk]` for entry/block parameters), and run a cross-ISA stack-frame ratio check flagging any secondary-backend function whose frame exceeds `2x` the primary backend's frame! Also set generous explicit PE stack reserves (`/stack:16777216`) when linking Windows executables instead of relying on Windows' 1 MiB default.
    * **Fixed-Range Branch ISAs & Per-Site Inline Expansion Bloat:** On fixed-width branch-offset ISAs (e.g., AArch64 `±128 MiB` `BL`, RISC-V `±1 MiB` `JAL`), never emit a single unbounded monolithic `.text` section for large binaries: once `.text` exceeds the branch window, linkers (`ld.lld`, `lld-link`) fail with `InputSection too large for range extension thunk`. Split `.text` into `<= 32 MiB` chunk sections (`.text`, `.text.1`, ...) with matching `.rela.text.*` relocation sections (or per-function subsections) so linkers place range-extension thunks cleanly at any binary size. Likewise, audit every pass that expands per-site runtime calls (such as inline allocator/RC fast paths) against real large-binary `.text` size and relocation counts—never let a cold-site multi-block inline expansion that still calls a helper bloat `.text` by 50–150% across hundreds of thousands of call sites!
- **Machine-IR Verifier:** Run an automated verifier on emitted machine IR before encoding bytes (checking register classes, live-in/live-out definitions, stack-frame balance, clobber sets, branch targets, and constant-time invariants).
- **Zero Host-Arch Contamination in Cross Runtimes & Host-Only Compilers:** Verify cross-compiled runtime archives contain zero host-architecture machine-code blobs (including runtime-written JIT/thread-entry trampolines inside shared pure-runtime source files—never write raw x86-64 opcodes into an `mprotect(RX)` page and jump into them on ARM64/RISC-V/macOS/Windows without explicit target-ISA gating!), zero unimplemented fallback syscalls (e.g., `mincore`/`VirtualQuery` needed by heap/rodata pointer probes on non-Linux OSes), and zero host-OS syscall numbers (Linux `x86_64` syscall numbers differ completely from Linux `aarch64`/`riscv64`, macOS `libSystem`, and Windows Win32!). Likewise, when building single-target ("host-only") compiler binaries for multiple OS/ISA platforms, audit that cross-compiling the compiler for every target stamps that target's host profile, native object/executable emitter, native linker/ABI verifier, and native shared-library suffix—never silently inheriting the build host's triple, object format, or linker invocation—and verify CI/release drivers invoke bare host-mode compilation flags (rather than cross-only `--target` flags) whenever `target == host`.

### 10.3 Real Execution of Every Cross-Compiled Binary
- Link full runnable executables (ELF64, Mach-O64 + valid ad-hoc codesign, PE32+ `.exe`, Wasm `.wasm`, MCU firmware) and **actually execute them**:
  - Host binaries natively + under Valgrind.
  - Cross Linux binaries (`aarch64`, `riscv64`) under `qemu-aarch64` / `qemu-riscv64` (or real hardware / CI runners).
  - macOS and Windows binaries on native CI runners (and static `otool`/`llvm-readobj`/`dumpbin`/`codesign --verify` inspection).
  - Wasm binaries under `wasmtime` / `wasmer` / headless browser.
  - MCU binaries under `qemu-system-arm` / `qemu-system-riscv32` / `simavr` / Renode.
  - GPU kernels under real CUDA/Vulkan/SPIR-V validator (`spirv-val`, `ptxas`) + GPU execution.
- Compare stdout/exit code bit-for-bit against the host reference baseline!

### 10.4 Post-Build Tree-Shaking & Binary Hygiene Audit
On every shipped executable and stripped user binary, run automated `nm` / `readelf` / `objdump` / `otool` / `strings` audits verifying:
- **Zero leaked compiler/backend symbols** in user executables or lightweight tools (e.g., an interpreter or user `"Hello, World!"` binary must not drag in backend codegen, optimizers, or unused OS linkers).
- **Stripped binary size budgets** (e.g., trivial program `< 50 KB` or `< 1 MB` self-contained standalone; track regressions continuously).
- **Zero hardcoded local build paths, zero `RPATH`/`RUNPATH` leaks, zero stray debug bytes** in `--strip` builds.
- **Dynamic Libraries & Native ABI Metadata:** If supporting native shared libraries, verify real compiled code (not 4-byte `xor eax,eax; ret` stubs), complete type/effect/ownership metadata sections, W^X memory protection (`PROT_READ|PROT_WRITE` never simultaneous with `PROT_EXEC` — use RELRO/GOT protection), and zero duplicate-runtime heap-split bugs.
  - **Multi-Page Section & GOT Spacing:** Test dynamic library and object emitters with multi-page `.text` payloads (`code.len > page_size`, e.g., `>= 16 KiB`), never only 4-byte unit-test stubs — hardcoded `got_base = 2 * page_size` or single-page segment offsets silently overlap `.text` and fail W^X/RELRO sealing on the first real-sized plugin!
  - **Freestanding Zero-Runtime Link Hygiene & Cross-ABI Leaf Primitives:** When emitting freestanding zero-runtime shared libraries or plugins, inspect every undefined symbol (`nm -u` / `objdump -r`) to verify that unused module-level metadata/constant initializers never drag in host allocator/runtime symbols; and verify every assembly/machine-code leaf primitive obeys the exact target calling convention (e.g., SysV `rdi/rsi/rdx` vs. Win64 `rcx/rdx/r8` with `rdx` preserved across `cqo; idiv`, AAPCS64 `x0/x1/x2`, RV64 `a0/a1/a2`) plus non-preemptible PIC relocations for `-shared` linking.
  - **Multi-Target Runtime Symbol-Table Parity (`nm -u` Diff Across Every Backend):** Whenever the lowering layer or native runtime adds new intrinsic, collection, RC, or I/O runtime helpers, immediately diff the full set of undefined symbols emitted for every first-party entry point (compiler, cross-compiler, playground/WASM driver, standard library) against **every** secondary target's embedded runtime table (e.g., Wasm32/WASI, freestanding MCU, GPU, or minimal cross-linker stubs) in a single automated sweep — never rely on whack-a-mole discovery during release packaging, and remember to keep indirect-call function tables (`call_indirect` / HOF dispatch tables) in sync with every newly added comparator/callback runtime helper!
  - **Target-Specific IR Intrinsics & Sentinel Callee Gating Across Shared Optimizers:** When a shared IR optimization pipeline runs ahead of multiple target backends (x86-64, ARM64, RISC-V, Wasm32), **every** pass that injects backend-specific IR opcodes or negative/sentinel callee IDs (such as stack `sret` slots, frame bump-arena marks/rewinds, or inline syscall/memory intrinsics handled only by one codegen backend) MUST be explicitly gated by the target's capability flag — never gate only one pass while letting sibling passes emit unlowerable target sentinels into other backends! Verify by compiling functions returning large multi-word structs/tuples (`5..=16` words) at `-O3` across **every** supported target backend.
  - **Zero Still-Reachable Process-Lifetime Runtime Buffers Under Valgrind:** Any process-lifetime runtime cache buffer (such as a cached executable-path `PATH_MAX` buffer, TLS scratch page, or global table) allocated through an allocator/mmap wrapper tracked by Valgrind MUST be released during runtime shutdown/leak-verification teardown so Valgrind reports strictly `0 errors` AND `in use at exit: 0 bytes in 0 blocks` (zero "still reachable" noise) across every binary and test!
  - **Host-to-Plugin Context Struct Integrity (No Shallow `ptr != 0` Tests):** Whenever a host runtime injects a versioned context struct (magic, version, struct size, allocator/GC/callback function pointers) into dynamically loaded plugins, test **every field and live callback invocation** end-to-end across a real `dlopen` boundary — never accept a shallow `rt_context_ptr() != 0` unit test that passes even when the symbol is stubbed to return an unrelated non-null base pointer!
  - **Topological Cross-Module Table Isolation & Dimensionless Facet Joins:** When building per-module symbol, type-alias, or physical-unit/facet tables across a multi-module workspace, merge **only** upstream transitive dependencies (`i < cur_idx` in topological order), never downstream callers/re-exporters (`i > cur_idx`), and ensure a module's own concrete `struct`/type declaration always shadows any unresolved imported alias of the same name. Likewise, in branch-join checks for auxiliary facets (physical units, taint, dimensions), never raise a facet mismatch error on structural arity differences (e.g., an unnarrowed union value of an 8-tuple vs. a 3-tuple branch) when neither branch carries a non-trivial facet!
  - **Shell Pipeline `pipefail` + `head -n 1` SIGPIPE Hazards:** In release, packaging, and test scripts running under `set -euo pipefail`, never pipe multi-line output (`find | sort`, `sed`, archive listings) into `| head -n 1` or `| grep -q` — when the consumer closes early, the upstream producer exits `141` (`SIGPIPE`) nondeterministically once output crosses a pipe buffer or scheduling boundary; use SIGPIPE-safe drains such as `awk 'NR==1{p=$0} END{if(p!="") print p}'` or read directly into variables/files.

### 10.5 Self-Hosting Bootstrap Fixpoint & Diverse Double-Compiling (DDC)
For self-hosting compilers:
1. **Pinned Reproducible Seed:** Build from a clean checkout using an explicitly pinned, checksum-verified seed binary/toolchain.
2. **Hermetic 3-Stage Cross-Directory Fixpoint (`stage2 == stage3`):**
   - Compile the compiler with `stage1` in directory `ws_a` under hermetic environment (`env -i SOURCE_DATE_EPOCH=0 LC_ALL=C TZ=UTC`) → `stage2.o` / `stage2`.
   - Compile the exact same source with `stage2` from a **different absolute directory** `ws_b` → `stage3.o` / `stage3`.
   - Assert **`sha256(stage2.o) == sha256(stage3.o)`** and **`sha256(stage2) == sha256(stage3)`**! (Building from two different directory paths immediately catches absolute-path leaks in debug info, diagnostics, or hashes; also verify `stage2` compiles real user code and isn't a trivial template copy!)
3. **Diverse Double-Compiling (DDC):**
   - Build two distinct `stage1` compilers (`stage1_A` via a different host compiler or `-O0`, and `stage1_B` via `-O3`).
   - Compile the full compiler with both and assert **`sha256(stage2_A.o) == sha256(stage2_B.o)`**.
4. **Zero-Host-Toolchain Clean-Room Build & Cutover Seed Continuity:** After retiring a bootstrap host language (e.g., C/Rust), verify a fresh clone with that host compiler absent from `PATH` builds and passes all fixpoint and test gates. During the transition from a legacy host-built release to the first pure self-hosted release, verify that CI and release workflows pin a checksum-verified self-hosted bootstrap seed for every native runner platform (never pointing at a legacy binary that lacks the new syntax or standalone object-emission ABI) and run green across every OS/ISA before tagging the final release.

---

# PART III — SCALABILITY, ECOSYSTEM HARDENING & RELEASE CERTIFICATION

---

## 11. Phase 11 — Algorithmic & Multi-Core Scalability Verification

Scalability has two orthogonal halves: **asymptotic scalability** (mandatory for *every* language implementation—compiler, runtime, and standard library—even purely single-threaded ones) and **parallel scalability** (required whenever the language or compiler executes across multiple cores).

### 11.1 Concentric Layer-by-Layer Algorithmic Scalability (`O(n log n)` Composition Discipline)
Do NOT wait until end-to-end benchmarks to discover quadratic blowups. Verify the entire codebase **in concentric layers, strictly from innermost to outermost** (e.g., Layer 0: primitives, interner, allocators, hashing, core collections → Layer 1: lexer, parser, AST/IR builders → Layer 2: resolver, type checker, static analyses → Layer 3: IR optimization passes, register allocator, emitters → Layer 4: whole-workspace compilation, incremental driver, linker, LSP/MCP, stdlib, runtime):
- **Compositional `O(n log n)` Invariant:** Prove and empirically verify that **every operation in each concentric layer runs in at most $O(n \log n)$ time** (or strictly tighter—$O(1)$, $O(\log n)$, or $O(n)$—where specified). Because quasi-linear bounds compose cleanly across concentric architectural rings,
  $$O(n \log n) \circ O(n \log n) = O\big((n \log n) \log(n \log n)\big) \approx O(n \log n),$$
  locking every inner layer to $\le O(n \log n)$ guarantees that outer layers built atop them remain quasi-linear as problem sizes grow—whereas a single unverified $O(n^2)$ helper in an inner ring silently turns outer passes into $O(n^3)$ or $O(n^4)$ cliffs!
- **Empirical `1x -> 8x` Benchmark Unit Tests (Hard `<= 9.5x` Gate):**
  For **every** operation in each layer (innermost ring first, certifying ring $k$ before moving to ring $k+1$), write dedicated scaling benchmark unit tests and run them at problem size **`1x`** and **`8x`** (chosen large enough to stay well above fixed startup overhead, with zero setup/teardown noise inside the measured closure, measured via unloaded pinned-core wall time and/or hardware-PMU `RetiredInstructions` + allocated heap bytes):
  - **`O(n log n)` quasi-linear layer gate:** Performance at `8x` problem size MUST be **no more than `9.5x`** the time/instructions taken at `1x` size (for large $n$, $\frac{8n \log_2(8n)}{n \log_2 n} = 8\left(1 + \frac{3}{\log_2 n}\right) \le 9.5$ once $n \ge 2^{16}$, and easily $\le 9.5\times$ for linear $O(n)$ ops at $\approx 8.0\times$, while an accidental $O(n^2)$ regression explodes to $\approx 64\times$!).
  - **Tighter per-class budgets when applicable:**
    - `O(1)` operations: `<= 1.5x` at `8x` size
    - `O(log n)` operations: `<= 2.0x` at `8x` size
    - `O(n)` operations: `<= 9.0x` preferred (`<= 9.5x` hard cap) at `8x` size
    - `O(n log n)` operations: **`<= 9.5x`** hard cap at `8x` size
    - Zero-allocation fast paths: assert `allocated_bytes == 0`
  - **Mandatory Negative Controls:** Include an intentional `O(n^2)` control (`~64x` at `8x` input) and an intentional heap-allocating control to prove the scaling harness actually fails closed on violations!

### 11.2 Concurrency, Race Freedom, Thread-Local Storage & Synchronization Audits
*(Required whenever the language supports threads, tasks, actors, async/await, STM, or automatic parallelization—and also for parallel compiler pipelines!)*
- **Hunt Every Process-Global Mutable Variable:** Audit the entire runtime and compiler for global static buffers (`errno`, `stat`/`timespec`/`wait4` scratch structs, free lists, RC drop worklists, active-BigInt counters, memo tables, STM transaction slots, PMU structs, arena pointers). Every per-thread scratch state MUST live in **true TLS** (`%fs`/`TPIDR_EL0`/`tp` or `thread_local`) or be synchronized with proper atomics/locks!
- **Atomic RC & Slab Safety:** If heap values cross threads, verify RC increments/decrements, slab freelists, and table growth (`realloc`/`munmap`) are strictly thread-safe (or prove thread-local ownership statically so shared values use atomic RC while thread-local values stay non-atomic).
- **Zero Spurious Thread-Creation Storms:** Use a **persistent work-stealing thread pool** (never `clone`/`pthread_create` + 4 MiB `mmap` stack per `parMap` call!), and ensure nested parallelism steals work instead of serializing behind a global lock or deadlocking!
- **Real Blocking Primitives:** Channels, mutexes, condition variables, STM `retry`, and async reactors MUST block via OS primitives (`futex`/`kqueue`/`WaitOnAddress`/`epoll`/`io_uring`), not busy-spin forever or return mock values.
- **Strict-IEEE Parallel Reductions:** Never auto-parallelize floating-point `+` or `*` reductions without explicit user opt-in (fast-math / approximate-float mode) or deterministic fixed-tree reduction order—because IEEE-754 floating-point addition is NOT associative!
- **Deterministic Parallel Compilation:** Verify `COMPILER_THREADS=1` and `COMPILER_THREADS=N` produce **bit-identical** object/executable SHA-256 outputs!
- **Stress & Race Detection:** Run high-contention multi-threaded stress suites under ThreadSanitizer (TSan), Helgrind/DRD, and repeated randomized thread schedules (checking deadlocks, livelocks, lost wakeups, and ABA bugs).

### 11.3 Physical-Core Scaling (`1C -> 2C -> 4C -> 8C -> 16C+`)
- **Multi-Core Speedup Curves:** Measure parallel workloads pinned to `1, 2, 4, 8, 16` physical cores (disabling SMT/HT interference when measuring physical scaling) and record:
  - Wall-clock speedup $S(p) = T_1 / T_p$ vs. ideal linear $p$.
  - Parallel efficiency $E(p) = S(p) / p$.
  - Hardware-PMU **retired-instruction overhead** $\text{Insns}(p) / \text{Insns}(1)$ (exposes spin-wait waste, excessive stealing, and atomic contention!).
  - Peak RSS vs. core count (exposes per-thread memory bloat).

---

## 12. Phase 12 — Tooling, Ecosystem Hardening & Release Certification Gate

### 12.1 Tooling, Interactive Protocols & Packaging Hardening
Language adoption fails if editors, REPLs, package managers, or installers break. Audit all non-compiler surfaces:
- **LSP & MCP Interactive Protocols:**
  - Verify multi-request streaming stdio sessions (200+ consecutive requests before clean EOF), request cancellation, partial-line/chunked reads, and strict JSON string escaping (control chars, quotes, backslashes, Unicode).
  - Verify diagnostics run the **real type/semantic checker** (not syntax-only parsing with hardcoded `warning_count: 0`!).
  - Verify hover, go-to-definition, references, rename, completions, semantic tokens, and code actions resolve real symbols—including standard-library/dynlib metadata and intra-doc symbol links.
  - **Cross-OS Path Separator, Drive-Root, `.exe` & URI Normalization:** Test every compiler, module-resolver, cache, test-runner, and LSP/MCP path helper on Windows-style paths (`C:\dir\file`, mixed `C:\a/b\c`, UNC paths, spaces in paths, `.exe` suffixes, `TEMP`/`TMP` directories, and `file:///C:/...` URIs)—never split paths solely on `'/'`, hardcode `/tmp`, or assume executable paths omit `.exe`!
  - **Config-File Safety:** Any installer/configurator editing user config files (`settings.json`, `mcp.json`, shell profiles) MUST create backups, write atomically (write temp + fsync + rename), and leave existing configs 100% intact on read/parse errors or `Ctrl-C` cancellation!
- **REPL / Interpreter / Shell & Test-Runner Engine Parity:**
  - Verify live static/type checking on source execution, real `stdin`/`stdout`/`stderr` streams, real OS subprocess/pipe execution, clean signal (`SIGINT`) handling without crashing the REPL, and Valgrind `0/0`.
  - **No Split Toy vs. Full Evaluators:** Whenever a toolchain has both a lightweight bootstrap/subset evaluator and a full-language interpreter (or native test runner), verify that every user-facing `test`, `run`, `cover`, and `doc` subcommand dispatches through the full-language engine rather than a forgotten subset evaluator—and execute the complete curated language/stdlib test suite end-to-end against the exact packaged CLI binary before release.
- **Standard-Library, Runtime & Plugin Discovery Across All Packaging Channels:**
  - Verify **every** installed binary automatically discovers **all** auxiliary libraries—the standard library, static runtime archives/startup objects, and dynamically loaded backend/plugin libraries—across every platform and package-manager layout (Debian/Ubuntu `lib/`, RPM/Fedora `lib64/`, Apple Silicon `/opt/homebrew/lib/`, user `~/.local/lib/`, Nix, Arch, Windows `%LOCALAPPDATA%`/`Program Files`/Scoop/WinGet/Choco, npm, PyPI, tarball, VS Code VSIX, and documented installer env overrides) with zero manual env vars required, and verify platform installers register `bin/` on `PATH` only when not already present. In multi-tier package loaders (`dylib -> IR -> source`), never suppress source loading when a prebuilt shared library matches timestamp parity unless every downstream checker/compiler pass actually consumes the binary's metadata directly—always verify compiling, linking, and running a program importing the installed standard library from a **clean unpacked release tarball** with zero repo checkout and zero env vars!
  - Verify CI builds in clean-room containers/runners with zero stray host dependencies, reproducible timestamps (`SOURCE_DATE_EPOCH`), valid checksums/signatures, POSIX/Bash-3.2 `set -u` safety (e.g., `${arr[@]+"${arr[@]}"}` for potentially empty arrays on macOS runners), and working uninstall/rollback.
- **Installer & Script Destructive-Overwrite Safety:**
  - Any installer, version-manager plugin, or packager script accepting an environment-variable path override MUST **fail closed** before deleting, replacing, or running `rm -rf` on an existing target directory if that directory contains VCS metadata (`.git` file/directory, `.hg`, `.svn`) or a project/package manifest—exiting non-zero with a clear diagnostic without modifying or deleting a single file.
  - Packaging and installer test suites MUST scrub inherited path-override environment variables from child environments by default (allowing only explicit temporary-directory overrides per subtest) and include a Red-Then-Green negative control proving a target containing VCS metadata or a project manifest is rejected untouched.
- **Documentation, Grammar, Editor & Formal-Proof Citation Lockstep:**
  - Verify syntax highlighters (TextMate, VS Code, Tree-sitter, REPL highlighter) stay token-for-token synchronized with the live compiler lexer (including every numeric/float suffix, keyword, escape, and operator) via automated parity tests.
  - Verify every public error/failure atom name and CLI behavior matches the language specification and authoring documentation verbatim.
  - If formal proofs (Lean/Coq/Isabelle) or design docs cite production source symbols/files, run a mechanical citation verifier asserting zero stale or renamed symbol references.
  - Keep specs, tutorials, AI authoring guides, and CLI help strictly synchronized with the live syntax and semantics; test every code example in docs/guides directly through the live compiler!

### 12.2 Machine-Verifiable Release Certification Scorecard
Do NOT declare a language implementation—**including its standard library**—complete, correct, stable, scalable, or performant until **every applicable row** below is checked with logged command output from the final commit across both the compiler/runtime AND the standard library:

| # | Track | Pillar | Certification Gate | Pass Criterion |
|---|---|---|---|---|
| 1 | **Top-Down** | Completeness | Production `main()` Reachability Audit | Zero silent stubs or unwired advertised passes/features/targets/flags; unimplemented items fail closed cleanly |
| 2 | **Top-Down** | Completeness | Multi-Vendor Cross-Review | `0` open confirmed P0/P1 findings across independent LLM reviewers after convergence rounds |
| 3 | **Top-Down** | Completeness | Near-100% Coverage & Phase-Change Gate | `0` failed/skipped tests; near-100% per-file line/branch/region coverage (`0` shadow tests) covering all corner cases & both sides (`T-1, T, T+1`) of every phase change |
| 4 | **Top-Down** | Correctness | Red-Then-Green, Focused Fork PRs & Negative Controls | Every bug fixed in user's fork via one focused PR per unique bug (`(PR filed by <agent_name> on behalf of <user_name>)`, forensic analysis, outstanding issues, RTG test); failing negative controls for every gate |
| 5 | **Top-Down** | Correctness | Stage-by-Stage Textual Debuginfo Validation | Tokens → AST → Typed AST/Proofs → IR → Lowering → Opt Diffs/Remarks → Peephole/MIR → Codegen dumped textually & LLM-validated across diverse tests/benchmarks |
| 6 | **Top-Down** | Correctness | Numerics & `libm` Oracle | BigInt tag/RC/algorithm tests pass; IEEE-754 specials & strict FMA pass; `libm` within `<= 0.5 ULP` (or documented bound) vs. MPFR across `0..1e308` |
| 7 | **Top-Down** | Correctness | Error/Exception Unwinding | Every error path preserves LIFO cleanup, accurate payloads, and `0` leaked objects/bytes |
| 8 | **Top-Down** | Stability | Fuzzing & Concolic Torture | Zero crashes, hangs, leaks, or differential mismatches across coverage fuzzing, AST differential fuzzing, concolic checks, and cache-poisoning mutation tests |
| 9 | **Top-Down** | Performance | Deep Profiling, Zero-CoW & Fast-Path Audit (`-O3 -g` / CoW Telemetry / PMU / Syscalls / PGO) | `-O3 -g` DWARF5 verified; opt-in copy/CoW telemetry & `perf script` caller attribution run; global fast-path latches verified `0`; all 9 unnecessary-copy/CoW anti-patterns, `O(N^2)` passes, duplicate analyses, trivial-CFG bloat, unfolded constant bridges, and syscall storms eliminated |
| 10 | **Bottom-Up** | Correctness | Multi-Tier & 4-Way C-Baseline Differential Parity | Bit-identical stdout/exit + zero leaked live objects across `C -O3 == Interpreter == AOT -O0 == AOT -O1..-O3` (+ cross-ISAs) on all benchmarks & fuzzed corpora, catching `-O0`-only cold-stub/regalloc drift |
| 11 | **Bottom-Up** | Performance | Direct LLM Disasm Audit & C-Compiler Comparison | Emitted disassembly audited directly by LLM AND compared side-by-side vs. `gcc`/`clang -O3` on the same problems; full table of compile time, stripped size, `1C`/`NC` wall time, Peak RSS & PMU |
| 12 | **Bottom-Up** | Soundness & Safety | Adversarial Safety, Representation-Boundary & Unsafe-Surface Audit | All 9 safety classes (UAF/double-free, OOB/unowned reads, uninit memory, null/wild/unaligned ptrs, single-source `PhysicalRep` + full representation × runtime-boundary cross-product matrix & tag integrity, unhandled exceptions/unwind, stack-probe/`SIGSEGV`/`SIGFPE`/`SIGILL`/`SIGBUS`/OOM, concurrent tearing, and complete `unsafe`/FFI inventory) probed with adversarial corner-case tests — `0` safe-code exploits, `0` surface-type-only runtime boundary emitters, & `0` unvetted unsafe islands |
| 13 | **Bottom-Up** | Stability | Valgrind (Allocator Hints), Guard Pages & Sanitizers | `0 errors / 0 leaks` (`0/0`) + zero live objects at exit + strict debug runtime + guard-page/poison checks (+ ASan/UBSan/MSan/TSan where applicable) across full test, safety-exploit, stdlib, and benchmark suites (AOT + interpreter), with all 5 Valgrind negative controls confirmed RED |
| 14 | **Bottom-Up** | Correctness | Cross-Backend Parity & Target Execution | All backends audited side-by-side for exact IR/feature completeness; every supported OS/arch/Wasm/MCU/GPU artifact links/validates & executes with identical behavior |
| 15 | **Bottom-Up** | Correctness | Bootstrap Fixpoint & DDC *(if self-hosted)* | Cross-directory hermetic `sha256(stage2) == sha256(stage3)` AND DDC `sha256(stage2_A) == sha256(stage2_B)` |
| 16 | **Cross-Cut** | Scalability | Concentric-Layer `O(n log n)` & `1C -> NC` Scaling | Every concentric layer passes `1x -> 8x <= 9.5x` tests (with `O(n^2)` negative controls); parallel workloads are race-free, deterministic, and scale cleanly across physical cores |
| 17 | **Cross-Cut** | Tooling | LSP / MCP / REPL / Packaging / Hygiene | Real semantic diagnostics, multi-request EOF/cancel safety, atomic config edits, stripped size & symbol tree-shake audits clean, lockstep spec/docs updated |
| 18 | **Cross-Cut** | Standard Library | Equal-Rigor Stdlib Certification | Entire standard library passes the same zero-stub audit, multi-LLM cross-review, near-100% corner-case & phase-change coverage, adversarial soundness/safety & unsafe-wrapper audit, Valgrind `0/0`, fuzzing, concentric `O(n log n)` scaling, and C-baseline benchmark/disassembly gates as the compiler |

---

## Quick-Start Execution Order for an LLM Agent

When invoked on a repository, execute **both Top-Down and Bottom-Up tracks** systematically:
1. **Inventory & Setup Fork:** Locate every production binary `main()`, CLI router, test runner, benchmark suite, unsafe/FFI surface, and CI/release workflow inside the user's forked checkout; enforce one small focused PR per unique bug (§0.1).
2. **Top-Down Completeness & Cross-Review (Phases 1–2):** Run production reachability census, multi-LLM cross-review, and near-100% phase-change coverage audit first so you never waste time optimizing dead code.
3. **Top-Down Increasing-Depth Stage Validation (Phases 3–5):** Dump textual debuginfo stage by stage (lexer → AST → types/proofs → IR → lowering → opt diffs → peephole → codegen) across a diverse test & benchmark corpus, validate every stage with an LLM, and run numerics + fuzzing/concolic torture.
4. **Bottom-Up Execution, Disassembly, Soundness/Safety & Runtime Hardening (Phases 7–10):** Run the C-baseline benchmark suite, perform direct LLM disassembly audits AND side-by-side disassembly comparisons against `gcc`/`clang -O3`, execute the 9-class adversarial soundness/safety exploit suite and unsafe/FFI inventory audit, enforce Valgrind (with custom-allocator hints) `0/0` + guard pages + sanitizers across tests and benchmarks, verify cross-backend completeness & target execution, and prove bootstrap fixpoint/DDC.
5. **Top-Down Deep Profiling, Copy/CoW Elimination & Concentric Scalability (Phases 6 & 11):** Certify concentric-layer `O(n log n)` (`1x -> 8x <= 9.5x`) and `1C -> 16C+` scaling; profile with DWARF5 `-O3 -g`, opt-in runtime copy/CoW telemetry, `perf script` caller attribution, `strace`, and PGO; eliminate all 9 unnecessary-copy/CoW anti-patterns, global fast-path latch poisoning, hidden side-table RC races, spinlocks, unfolded constant bridges, and redundant/inverted passes—feeding fixes back through both tracks.
6. **Tooling & Final Sign-Off (Phase 12):** Harden LSP/MCP/REPL/packaging and present logged evidence for every row of the 18-gate certification scorecard across both the compiler/runtime and the standard library.
