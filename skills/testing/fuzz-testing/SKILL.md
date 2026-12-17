---
name: fuzz-testing
license: MIT
description: Use when code parses or decodes untrusted bytes or strings (parsers, deserializers, protocol and file-format readers) — write a coverage-guided fuzz target with the ecosystem's native fuzzer, seed a corpus, run it in bounded CI jobs, and turn every crash into a minimized, reproducible regression test.
metadata:
  category: testing
  agent_type: general-purpose
---

# Fuzz Testing

Unit tests check the inputs you thought of. A coverage-guided fuzzer mutates inputs, keeps the ones
that reach new code, and finds the cases you did not think of — usually crashes, hangs, and memory
errors in code that reads untrusted data. This skill sets up a fuzz target, runs it within a time
budget, and turns what it finds into ordinary regression tests.

## When to Use

- A function parses, decodes, or deserializes input that comes from users, files, or the network
- A crash or panic in production has no reproducing input
- Before releasing a new parser, codec, or protocol handler, or after rewriting one
- A security review asks for evidence that an input-handling path does not crash

## When NOT to Use

| Instead of fuzz-testing | Use |
|-------------------------|-----|
| Raising line or branch coverage of ordinary business logic | `test-coverage` |
| Diagnosing a failure you can already reproduce | `diagnose` or `systematic-debugging` |
| Checking invariants over generated structured values in unit tests | Property-based tests inside `tdd-workflow` |
| Probing a deployed web API with malformed requests | `security-scan` and `pr-security-review` |

## Prerequisites

- The ecosystem's fuzzer (see the table in step 1) and a build of the code under test
- A small set of valid sample inputs to use as the seed corpus
- A CI job or local machine where a fuzz run can be time-boxed

## Workflow

### 1. Pick the Native Fuzzer

| Ecosystem | Fuzzer | Run (time-boxed) |
|-----------|--------|------------------|
| Go | built-in (`func FuzzXxx(f *testing.F)`) | `go test -run '^$' -fuzz=FuzzParse -fuzztime=60s ./parser` |
| Rust | `cargo-fuzz` (libFuzzer) | `cargo fuzz run parse -- -max_total_time=60` |
| C / C++ | libFuzzer with AddressSanitizer | `./parse_fuzzer -max_total_time=60 corpus/` |
| C / C++ | AFL++ with AddressSanitizer | `afl-fuzz -i corpus/ -o findings/ -V 60 -- ./parse_target @@` |
| Python | Atheris | `python fuzz_parse.py -max_total_time=60 corpus/` |
| Java / JVM | Jazzer | `jazzer --cp=<classpath> --target_class=ParseFuzzer -max_total_time=60` |

Use the fuzzer the ecosystem already supports before adding a new tool to the build. In the AFL++
command, `@@` is replaced by the input file path; drop it for a target that reads stdin.

### 2. Write One Narrow Target

A target takes the fuzzer's bytes and calls one entry point. It must be deterministic, fast, and free
of side effects (no network, no writes outside a temp directory, no global state that leaks between
runs). Treat expected rejections — a returned parse error — as success; only crashes, panics,
sanitizer reports, timeouts, and broken invariants are findings.

```go
func FuzzParse(f *testing.F) {
    f.Add([]byte(`{"id":1}`))
    f.Fuzz(func(t *testing.T, data []byte) {
        v, err := Parse(data)
        if err != nil {
            return
        }
        if _, err := Parse(v.Encode()); err != nil {
            t.Fatalf("round trip failed: %v", err)
        }
    })
}
```

A round-trip check (decode, encode, decode again) finds logic bugs that do not crash.

### 3. Seed and Bound the Run

- Put a few valid, small examples in the seed corpus; add a dictionary of format keywords when the
  fuzzer supports one
- Cap input size, per-input time, and memory so a single slow input does not stall the run
- Run a short job (one to five minutes) on pull requests that touch the target, and a longer
  scheduled job; keep the growing corpus as a build artifact or in a separate store, not in the
  main tree

### 4. Triage Each Finding

1. Reproduce with the saved crash input (for example `go test -run FuzzParse/<id>`, or pass the crash
   file to the fuzzer binary)
2. Minimize it (`cargo fuzz tmin parse <crash-file>`, or
   `./parse_fuzzer -minimize_crash=1 -exact_artifact_path=minimized <crash-file>` for libFuzzer);
   Go's fuzzer minimizes before saving
3. Add the minimized input as a regression test that runs in the normal test suite. Commit only
   synthetic or scrubbed inputs (a seed or crash taken from production traffic can carry real user
   data), and confirm the scrubbed input still reproduces the failure
4. Fix the cause, then rerun the fuzzer from the existing corpus to confirm the crash is gone

The same care applies outside the repository: crash files, corpora, and fuzzer logs uploaded as CI
artifacts can contain the same user data, and anyone who can read the run can usually download them.
Upload only synthetic or scrubbed inputs, and reproduce from an unscrubbed original in a
restricted place.

## Common Rationalizations

| Rationalization | Reality |
|-----------------|---------|
| "We validate input already" | The validator is code too; fuzz it with the parser behind it |
| "It ran for a minute and found nothing" | A short run is a smoke check; coverage growth over a longer schedule is the evidence |
| "The crash input is garbage no user would send" | Attackers send exactly that; a crash on any input is a bug |
| "The target can call the whole service" | Wide targets are slow and flaky; fuzz one entry point per target |

## Red Flags

- A target that catches every panic or exception and returns, hiding the findings
- Fuzz jobs with no time limit blocking pull requests, or jobs that were disabled after one failure
- Crash inputs fixed in code but not kept as regression tests
- The fuzzer runs without the sanitizer for C or C++ code

## Verification

- [ ] The target builds and the fuzzer reports growing coverage in its first minutes
- [ ] Every crash found has a minimized input checked in as a regression test that now passes
- [ ] The pull-request fuzz job is time-boxed and its corpus is stored outside the main tree
- [ ] Rerunning the fuzzer on the stored corpus after the fix reports no crash

If coverage stops growing after a fix, check whether the valid seed inputs are now rejected too. If
they are, the fix or the target is too broad: narrow it until both the crash regression test and the
valid seeds pass. Do not restore the crashing code or commit a failing test to get coverage back.

## Tips

- Fuzz the lowest-level parser first; higher layers inherit its robustness
- Watch for timeouts as well as crashes — quadratic behavior on crafted input is a denial-of-service
  bug
- OSS-Fuzz and ClusterFuzzLite can run the same targets continuously for open-source projects
