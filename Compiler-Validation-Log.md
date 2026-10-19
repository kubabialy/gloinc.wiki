# Compiler validation log

PERF-001 through PERF-009 record issues found while validating compiler correctness
and scaling on larger programs after 0.1.0. All nine items are implemented and
verified in 0.2.0.
These IDs are a record of that investigation, not an ongoing performance roadmap.

The [compiler validation record](https://github.com/kubabialy/gloinc/blob/master/docs/compiler-validation.md)
contains the dated findings, changes, measurements and limitations. The
[0.2.0 development record](https://github.com/kubabialy/gloinc/blob/master/docs/release-0.2.0-draft.md)
defines release scope. Correctness regressions and acceptance fixtures live in
the compiler repository; timings are observations, not CI speed thresholds.

## Follow-up compiler checks, 2026-10-18–19

These changes extend the completed investigation:

- Constant-stride loop versioning proves complete unsigned input/output groups
  with an overflow-safe entry predicate and retains the checked fallback.
- Native object/executable output uses an AoT target machine, preserving host
  features and Linux PIC while avoiding the JIT's large code model.
- Adjacent f32/f64 multiply/add finite checks can share the sum check when no
  observable effect, unsafe read or other failure is crossed. Separate rounding
  is preserved, including mixed-IR poison/undef handling.
- Ordered dot reductions can defer finite checks to the loop exit only when GIR
  proves initialized local storage, safe reads, a private accumulator, termination
  and no crossed effects or other failures. A runtime range predicate chooses
  that loop or the checked fallback. Arbitrary borrowed slices and arena/vector
  buffers do not qualify. No fast math, reassociation or FMA is added.

The [compiler journal](https://github.com/kubabialy/gloinc/blob/v0.2.0/docs/compiler-validation.md)
records unchanged-source measurements, numerical oracles, failed attempts,
code-size costs and limitations. The [release guide](https://github.com/kubabialy/gloinc/blob/v0.2.0/docs/release-0.2.0.md)
records candidate validation separately from development experiments.

The 2026-10-19 candidate audit passes 1,078 core tests on macOS ARM64 and Ubuntu
ARM64, 552 installed and 552 relocated package tests on each, and 1,078 macOS
ASan/UBSan core tests. All four complete-suite reports have 1,121 passes and
exactly the four documented unsupported async/spawn failures. Hosted macOS ARM64 and
Ubuntu x86_64 checks passed for `a1ec915` in [run 39245281287](https://github.com/kubabialy/gloinc/actions/runs/39245281287).
Both hosted platforms pass the same core/package/full-suite counts, and macOS
passes the complete ASan/UBSan core. Release assets retain the reports and
archive provenance.

## Completed items

- [x] **PERF-001 — Compiler stage timings and repeatable baselines.**
  Record parsing/module loading, semantic checks, GIR generation/verification,
  lowering, LLVM optimization, object generation and linking separately, with
  function/operation counts at useful boundaries. Preserve the current normal
  CLI output unless instrumentation is explicitly requested.
  **Done when:** timings have documented boundaries and overhead; the greeter,
  modular task runner and arithmetic size series can be compared before/after
  with versions, flags, hashes, raw samples and checked executable results.
  Keep compilation and application timings separate; alternate implementations
  and report variation. Add a working platform-specific RSS measurement before
  making memory claims. Timing thresholds belong on controlled benchmark hosts.
  **Completed locally after 0.1.0:** `--time-compilation` emits opt-in JSON with
  exclusive stage times, IR counts and compiler RSS. Alternating release/plain/
  timed baselines, overhead, source hashes and checked outputs are recorded in the repository validation record.

- [x] **PERF-002 — Reuse fixed-array storage during indexed reads.**
  Reduce the alphabet-copy case to a compiler regression and trace immutable
  array values, addressability and temporary materialization through GIR.
  Start with `CodeGen::gen_array_address` in [codegen.cpp](https://github.com/kubabialy/gloinc/blob/master/src/codegen.cpp).
  Preserve value-copy semantics, evaluation order and temporary lifetimes.
  **Done when:** optimized direct indexing of the alphabet has no whole-table
  copy per lookup, the slice workaround is unnecessary for that case, and a
  repeated same-source comparison records the improvement. Cover mutable and
  immutable locals, fields, nested arrays, returned temporaries and mutation
  through aliases; invalid indices must still trap. Check GIR and assembly.
  **Completed locally after 0.1.0:** semantic storage planning reuses the existing
  GIR stack, field and array operations. The regression failed before the fix;
  correctness checks and the same-source benchmark pass after it. See the
  repository implementation and validation record. This is not yet a published release.

- [x] **PERF-003 — Bound compilation cost of large array initializers.**
  Reproduce the stalled repeated-byte initializer at increasing sizes. Measure
  repeat initialization separately from `zeroed`, including nested arrays,
  compile time, IR size and memory. `LowerRepeatArray` already emits a counted
  loop and direct zero-array stores already use memset in
  [lowering.cpp](https://github.com/kubabialy/gloinc/blob/master/src/lowering.cpp); investigate aggregate loads/stores and
  subsequent LLVM expansion before adding a redundant mechanism.
  **Done when:** initialization remains compact through the relevant lowering
  stages; a documented bounded run completes the formerly stalled case with
  recorded scaling. Initializer expressions evaluate exactly once, bytes and
  element values are correct, and zero-length/nested/nontrivial zero values
  retain their language rules. Use bulk initialization only when its byte
  representation is valid; do not silently move fixed arrays to heap storage.
  **Completed locally on 2026-10-12 for stored repeats:** a verified GIR fill
  replaces the temporary aggregate copy, including nested repeat chains.
  Both 16 KiB timeout cases and 1 MiB probes now finish in about 110 ms under
  `-O2`. General by-value array ABI costs remain outside this fix; see the repository validation record.

- [x] **PERF-004 — Remove unreachable functions before expensive lowering.**
  Add reachability analysis at the GIR boundary for executable builds, with
  explicit roots for the entry point and runtime/ABI requirements. Account for
  calls, methods, recursion and generic specializations; preserve all semantic
  checking and the visibility/export contract of other compilation modes.
  **Done when:** the greeter drops unused process APIs before LLVM optimization,
  needed code and diagnostics remain correct, and function counts, build time
  and binary size are compared with the recorded baseline. Module/object
  output and JIT entry requirements have explicit coverage.
  **Completed locally on 2026-10-12:** executable/JIT lowering prunes checked
  source functions through GIR after all source and initial IR checks. The
  greeter reaches lowering with 10 bodies instead of 133; module/object output
  retains its functions. Validation and before/after measurements are in the repository record.

- [x] **PERF-005 — Compact checked arithmetic and investigate optimized-build scaling.**
  Compare the current widened arithmetic/truncate/extend guards with LLVM
  overflow intrinsics and semantics-preserving GIR simplification. Profile
  inlining and large basic blocks on the arithmetic size series; `InstCombine`,
  known-bits analysis and `MachineCombiner` were prominent in the sampled build.
  **Done when:** the comparison records compile time, IR/code size and execution
  speed, with a measured explanation for accepted changes. Signed/unsigned
  boundaries, all widths, overflow, division/remainder by zero and signed
  minimum with -1 keep their defined behavior. The 9.35 s result is a baseline,
  not a promised speedup target. Keep the checks expressed through GIR.
  **Completed locally on 2026-10-12:** GIR constant/identity folding, source-width
  overflow intrinsics and bounded native inlining. The largest executable
  comparison improves 5.09×; exported-object controls catch and resolve the
  large intrinsic-only regression. Small execution costs and all measurements
  are recorded in the repository validation record, with macOS/Linux and sanitizer validation.

- [x] **PERF-006 — Base64 decoding and proof-based loop-check elimination.**
  Separate codec structure from compiler work: compare the current decoder
  with a loop whose complete groups have been validated, retaining separate
  padding/tail handling. Use comparable phase timers; the report's C phase
  values are rounded CPU times while Gloin's are monotonic wall times.
  Track source/destination/table bounds and arithmetic proofs through GIR,
  accounting for aliasing and mutation that can invalidate a proof.
  **Done when:** equivalent input/output, malformed alphabet/padding/tail cases,
  exact buffer boundaries and undersized output are verified; assembly and
  phase timings identify which changes removed work. Division/remainder by
  powers of two already become shifts/masks here, so missing bitwise syntax
  is not the demonstrated cause. Unproven accesses must retain guards.
  **Completed locally on 2026-10-12:** GIR local promotion and bounded unsigned
  range proofs, a grouped decoder with explicit buffer errors, and independent
  compiler/source/C comparisons. The combined O2 decoding gain is about 2.5×,
  chiefly from source structure; the same grouped source improves 1.8–1.9× at
  O0 from compiler changes. Validation and limits are recorded in the repository validation record.

- [x] **PERF-007 — Matrix bounds proofs and floating-point vectorization.**
  Investigate the retained inner-loop bounds guard separately from finite-result
  checks. Inspect LLVM vectorization decisions and preserve ordered additions
  and observable floating-point/trap behavior. Any change to the finite-value
  language policy requires its own design decision.
  **Done when:** controlled variants quantify the effects independently, with
  identical mathematical work, correct results across matrix sizes, and checks
  for non-finite intermediates and accumulation-order changes. Record the
  remaining scalar/vector operations; do not infer a cost per check from the
  aggregate 1.117× timing or enable fast-math globally.
  **Implemented locally:** bounded GIR loop versioning supplies a proven
  bounds fast path and checked fallback. Controlled matrix measurements and
  ordered/non-finite regressions are recorded in the repository validation record. Checked floating-point
  reduction vectorization remains an opportunity; the current loop is scalar.
  **2026-10-18 follow-up:** GIR now versions unsigned complete-group loops such
  as a three-byte input/four-byte output encoder, with overflow-safe capacity
  guards, a checked fallback and SSA joins for tail counters. Same-source
  encoding time falls 26–28% on the measured M2 workloads; its fast loop has
  24 instructions/one conditional branch versus 36/five before and 23/one in C.
  Updated Gloin and C encoding medians differ by about 0.5%, with overlapping
  sample ranges. Validation passes 1,067 macOS core tests, 107 Linux tests and
  79 ASan/UBSan tests. See the
  [measurement and limits](https://github.com/kubabialy/gloinc/blob/master/docs/compiler-validation.md#strided-encoder-loop-versioning--2026-10-18).

- [x] **PERF-008 — Lower exact widening locally; profile interpreter dispatch.**
  Trace `std.i64_from_i32`, which previously called `__std_i64_from_i32` for every
  Brainfuck tape move. Represent exact numeric widening through the checked
  compiler/GIR path so lowering can use a sign extension while preserving the
  public result's always-OK contract. Keep narrowing/rounded conversions distinct.
  **Done when:** the move loop no longer calls the runtime for this conversion;
  minimum, maximum and negative inputs are exact in JIT and native modes.
  Measure both Brainfuck workloads separately. Profile remaining checked tape
  increments, nullable accesses and dispatch before changing them. Revisit
  dispatch when switch/match has an agreed design; do not invent syntax here.
  **Implemented locally:** verified GIR exact widening removes the conversion
  call. Both unchanged interpreter workloads pass their checksums, with separate
  before/after measurements and profiles recorded in the repository validation record. All other checks remain.

- [x] **PERF-009 — Reproduce and resolve reported capability-conversion failures.**
  Program validation found lowering failures for direct extraction of
  `result<&T>` into `*T`, and loading a mutable row slice directly into a
  const-element slice; intermediate bindings avoid them. Reduce each case and
  check it against the existing capability rules in [the IR guide](https://github.com/kubabialy/gloinc/blob/master/docs/lowering.md).
  **Done when:** semantically permitted weakening works both directly and through
  intermediate bindings with verified GIR. Result access still requires its
  success proof, and invalid strengthening fails during semantic checking with
  a useful diagnostic. Add positive and negative cases across modules/generics
  where relevant. Treat this as a correctness issue, not a benchmark speedup.
  **Completed locally after 0.1.0:** both reports reproduce in minimal GIR
  regressions and are fixed without relaxing the source capability rules or
  result/load verifiers. See the repository implementation and validation record.
