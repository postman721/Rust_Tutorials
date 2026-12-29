# Rust 2024 memory and validation

Debian 13 stable (Trixie) · Linux x86-64 · Bash

Choose A for a Debian-only setup, including line coverage. Edition 2024 requires Rust 1.85 or newer. Only apt-get needs administrator privileges.

### 1. Install the shared tools

```bash
sudo apt-get update
sudo apt-get install bash coreutils grep mawk perl \
  build-essential ca-certificates \
  valgrind libc6-dbg time hyperfine
```

Valgrind includes Memcheck, Massif and `ms_print`. The `time` package supplies `/usr/bin/time`. Hyperfine repeats benchmarks. Run the apt-get commands as root without `sudo` if needed.

### 2A. Use Debian packages only

```bash
sudo apt-get install rustc cargo rustfmt rust-clippy llvm-19 rust-all
```

This provides the compiler, Cargo, formatter, linter and LLVM tools for pages 2–6. Debian’s Rust 1.85.1 uses LLVM 19. Check `rustc -Vv` before pairing another compiler with these tools.

### 2B. Alternatively, use rustup for stable and nightly

```bash
sudo apt-get install rustup
export PATH="$HOME/.cargo/bin:$PATH"
rustup toolchain install stable --profile minimal \
  --component rustfmt,clippy --no-self-update
export RUSTUP_TOOLCHAIN=stable
rustup toolchain install nightly --profile minimal \
  --component miri,rust-src,llvm-tools-preview --no-self-update
```

If rustup already manages your tools, skip its apt-get line. Repeat both exports in new shells. Page 7 installs the additional Cargo tools as your regular user.

> Do not combine 2A and 2B. Debian’s rustup package conflicts with its rustc, Cargo, rustfmt and Clippy packages. If APT proposes removing tools you need, cancel and use a separate environment.

### 3. Check the active tools

```bash
rustc -Vv
cargo -V
cargo fmt --version
cargo clippy --version
valgrind --version
```

References · [Debian rustc](https://packages.debian.org/trixie/rustc) · [rustup](https://packages.debian.org/trixie/rustup) · [Rust 2024](https://doc.rust-lang.org/stable/edition-guide/rust-2024/)

---

## Create a small test library

Start in a directory where you can create a new project. Keep the same shell for this walkthrough. The example counts line-feed bytes in arbitrary input, including invalid UTF-8. A final unterminated line adds zero to the count.

### 1. Create a fresh Rust 2024 project

```bash
cargo new --edition 2024 --lib --vcs none bytecount && cd bytecount
grep '^edition' Cargo.toml
```

Expect `edition = "2024"`. Stop if either command fails. Use the file-writing commands only in this new example.

### 2. Add a function, two unit tests and a documentation test

```bash
cat > src/lib.rs <<'RS'
/// Count line-feed bytes.
///
/// ```
/// assert_eq!(bytecount::count_lf(b"a\nb\n"), 2);
/// ```
pub fn count_lf(data: &[u8]) -> usize {
    data.iter().filter(|&&byte| byte == b'\n').count()
}

#[cfg(test)]
mod tests {
    use super::count_lf;

    #[test]
    fn empty() {
        assert_eq!(count_lf(b""), 0);
    }

    #[test]
    fn binary() {
        assert_eq!(count_lf(b"\xff\n\nend"), 2);
    }
}
RS
```

### 3. Lock dependencies and run both kinds of tests

```bash
cargo generate-lockfile
cargo test --locked --lib
cargo test --locked --doc
```

Expect two unit tests and one documentation test to pass. In an existing project, keep its lockfile. Start with the Cargo checks on page 3 and substitute your own test names and binaries.

---

## Compare two allocation strategies

Both modes process 64 MiB of synthetic data. One allocates the entire input at once. The other reuses a 64 KiB block. The repeated byte pattern makes the expected answer easy to verify before measuring memory.

### 1. Add the executable to the example project

```bash
cat > src/main.rs <<'RS'
use bytecount::count_lf;
use std::hint::black_box;

fn main() {
    let (size, repeats) = match std::env::args().nth(1).as_deref() {
        Some("whole") => (64 * 1024 * 1024, 1),
        Some("chunked") => (64 * 1024, 1024),
        _ => panic!("choose whole or chunked"),
    };

    let mut block = vec![b'x'; size];
    for byte in block.iter_mut().step_by(64) {
        *byte = b'\n';
    }

    let mut total = 0;
    for _ in 0..repeats {
        total += count_lf(black_box(&block));
    }
    assert_eq!(total, 1_048_576);
    println!("{total}");
}
RS
```

### 2. Format the new example and run reusable project checks

```bash
cargo fmt --all
cargo fmt --all -- --check
cargo check --locked --all-targets
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo test --locked --release
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps
```

The first line rewrites source files. Start with the second line for a read-only formatting check. If a test fails, run just that test with a backtrace. Confirm that the filter selected one test.

```bash
RUST_BACKTRACE=1 cargo test --locked --lib -- tests::binary --exact
```

### 3. Check the optimized executable

```bash
cargo build --locked --release
target/release/bytecount whole
target/release/bytecount chunked
```

Both commands should print `1048576`. The example measures allocation and scanning in memory.

---

## Find invalid accesses and leaks

Run Memcheck on the binary directly to keep Cargo out of the report. The debug build provides line numbers. Scanning 64 MiB under Memcheck can take a few minutes.

### 1. Build with debug information

```bash
cargo build --locked
mkdir -p reports
```

### 2. Run Memcheck

```bash
valgrind --tool=memcheck --leak-check=full \
  --show-leak-kinds=all --errors-for-leak-kinds=definite,indirect \
  --track-origins=yes --error-exitcode=77 \
  --log-file=reports/memcheck.log target/debug/bytecount chunked
status=$?
tail -n 18 reports/memcheck.log
printf 'Exit status = %s\n' "$status"
```

Look for exit status 0 and `ERROR SUMMARY: 0 errors`. Status 77 flags an error under these settings. A different failure may come from the program or the tool itself. Read the full log starting at the first error.

### 3. Check the unit tests under Memcheck

This library has no external dependencies, so rustc can build its test harness directly. For a project with dependencies, use `cargo test --no-run` and pass the printed test executable path to Valgrind.

```bash
rustc --edition=2024 --test -g src/lib.rs -o target/unit
valgrind --leak-check=full --error-exitcode=77 \
  --errors-for-leak-kinds=definite,indirect \
  target/unit --test-threads=1
```

### 4. Interpret the first report

Invalid reads and writes suggest a bad address, length or lifetime. For uninitialized data, use the origin trace. Start at the first frame in your code and keep the triggering input.

Definitely lost means no pointer to the allocation remains. Indirectly lost means it was reachable only through another lost allocation. Fix the first lost owner and retest. Inspect possibly lost and still reachable blocks separately, especially when memory grows with repeated work.

> A clean report covers the paths that ran. Include empty input, normal input, maximum sizes and failures. Avoid running a sanitizer-instrumented executable under Valgrind.

Reference · [Valgrind Memcheck manual](https://valgrind.org/docs/manual/mc-manual.html)

---

## Measure peak memory and speed

Run these commands after the release build on page 3. Use a quiet machine. Always check that both versions produce the same result before comparing their performance.

### 1. Record peak resident memory

```bash
mkdir -p reports
for mode in whole chunked; do
  /usr/bin/time -f 'elapsed=%e s  peak_RSS=%M KiB' \
    -o "reports/$mode.time" target/release/bytecount "$mode"
  echo "$mode"
  cat "reports/$mode.time"
done
```

Peak resident set size (RSS) includes resident memory for the whole process. Divide KiB by 1,024 to get MiB. Compare each mode in its own process because the recorded peak never decreases within a run.

### 2. Identify the largest heap allocations

```bash
for mode in whole chunked; do
  valgrind --tool=massif --massif-out-file="reports/$mode.massif" \
    target/release/bytecount "$mode"
  ms_print "reports/$mode.massif" > "reports/$mode.heap.txt"
  echo "$mode"
  awk -F= '/^mem_heap_B=/ && $2>m {m=$2} END {print m, "bytes"}' \
    "reports/$mode.massif"
done
```

The command prints the largest sampled useful heap size. Open each `.heap.txt` file to find the peak snapshot and the allocation call tree. Massif samples the heap, so its values can differ from RSS.

### 3. Time repeated runs without the profiler

```bash
hyperfine --warmup 3 --runs 10 \
  --export-json reports/timing.json \
  'target/release/bytecount whole' \
  'target/release/bytecount chunked'
```

Compare elapsed times and their spread. The two modes allocate and initialize different amounts of data. Reuse also changes cache behavior. These timings describe the complete example, including startup.

> In a Debian 13 run, whole and chunked peaked at 66,648 and 1,108 KiB RSS. Massif sampled 67,109,888 and 66,560 bytes of useful heap. Your numbers will vary. A smaller peak alone cannot establish that a leak was fixed.

References · [Massif](https://valgrind.org/docs/manual/ms-manual.html) · [Hyperfine](https://github.com/sharkdp/hyperfine)

---

## Measure test coverage with Debian LLVM

Use this page for option A. Option B uses the Cargo commands on page 7. Both approaches measure which lines ran during the unit tests. The example uses a standalone library with no dependencies.

### 1. Check the LLVM versions

```bash
rustc -Vv
llvm-profdata-19 --version
llvm-cov-19 --version
```

On Debian 13, the example compiler and both tools use LLVM 19. If the compiler reports another LLVM major version, use matching tools. An incompatible profile format can cause the merge step to fail.

### 2. Instrument the test executable and collect a profile

```bash
mkdir -p target reports
rustc --edition=2024 -C instrument-coverage --test src/lib.rs \
  -o target/coverage
LLVM_PROFILE_FILE=reports/unit.profraw target/coverage
```

Expect two passing tests. The profile belongs to this instrumented build. Regenerate it after source changes and keep results from unrelated builds separate.

### 3. Merge the profile and inspect the totals

```bash
llvm-profdata-19 merge -sparse reports/unit.profraw \
  -o reports/unit.profdata
llvm-cov-19 report target/coverage \
  -instr-profile=reports/unit.profdata
```

In the Debian 1.85.1 run, the report showed 10 measured lines and zero missed lines. This includes the inline tests and excludes the separate executable in `src/main.rs`.

### 4. Generate a readable HTML report

```bash
llvm-cov-19 show target/coverage \
  -instr-profile=reports/unit.profdata \
  -format=html -output-dir=reports/coverage
```

Open `reports/coverage/index.html` in a browser. Select `src/lib.rs` to see execution counts. An uncovered line suggests a missing case. A covered line still needs an assertion that checks its result.

> Try adding `assert_eq!(count_lf(b"abc"), 0);` inside the empty-input test. Rerun steps 2–4. This checks nonempty input with no separator even if the coverage percentage stays the same.

References · [Rust coverage instrumentation](https://doc.rust-lang.org/rustc/instrument-coverage.html) · [LLVM coverage reports](https://llvm.org/docs/CommandGuide/llvm-cov.html)

---

## Run the optional nightly checks

Use installation B from page 1. Debian stable supplies rustup. Rustup downloads Miri, Rust sources and the LLVM component. Cargo installs the two additional tools from crates.io. The first run needs network access.

### 1. Prepare the user tools

```bash
export PATH="$HOME/.cargo/bin:$PATH"
rustc +nightly -Vv
cargo +nightly miri setup
cargo +nightly install --locked cargo-llvm-cov
cargo +nightly install --locked cargo-fuzz
```

If a nightly lacks a component, select a dated nightly that includes it. Use the same date for installation and every `+nightly` command. Record versions when comparing results across runs.

### 2. Check for undefined behavior with Miri

```bash
cargo +nightly miri test --locked --lib
cargo +nightly miri test --locked --lib -- tests::binary --exact
```

Expect two tests in the first run and one in the second. Start with the first reported invalid operation. Check ownership, pointer lifetime and alignment. Miri can reject unsupported operating system calls. Keep host integration tests in a separate native run.

### 3. Run AddressSanitizer on Linux x86-64

```bash
RUSTFLAGS="-Zsanitizer=address" cargo +nightly test \
  --locked --lib --target x86_64-unknown-linux-gnu
```

Look for invalid memory accesses such as use after free. Save the first report and the input. This command instruments the test build and uses the prebuilt standard library.

> If LeakSanitizer explicitly reports blocked process tracing, prefix the affected command with `ASAN_OPTIONS=detect_leaks=0`. That run checks invalid accesses only. Keep the separate Memcheck leak test on page 4 and leave leak detection enabled on unrestricted hosts.

### 4. Check coverage through Cargo

```bash
cargo +nightly llvm-cov --locked --lib --fail-under-lines 90
cargo +nightly llvm-cov --locked --lib --html \
  --output-dir reports/coverage
```

The first command fails below an example threshold of 90% line coverage. Choose a threshold appropriate to your project. Open `reports/coverage/html/index.html` for the annotated report.

References · [Miri](https://github.com/rust-lang/miri) · [Rust sanitizers](https://doc.rust-lang.org/unstable-book/compiler-flags/sanitizer.html) · [cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov)

---

## Fuzz the library and replay inputs

Use option B and install cargo-fuzz on page 7 first. The target compares the example function with an independent calculation. Splitting on line feeds produces one more segment than the number of separators, including for empty input.

### 1. Initialize a target in the new example only

```bash
cargo +nightly fuzz init
cargo +nightly fuzz list
```

Expect `fuzz_target_1`. Run initialization once. If your own project already has a `fuzz/` directory, use its existing targets and skip the file-writing command below.

```bash
cat > fuzz/fuzz_targets/fuzz_target_1.rs <<'RS'
#![no_main]
use libfuzzer_sys::fuzz_target;

fuzz_target!(|data: &[u8]| {
    let expected = data.split(|&b| b == b'\n').count() - 1;
    assert_eq!(bytecount::count_lf(data), expected);
});
RS
```

### 2. Run a bounded fuzz test

```bash
cargo +nightly fuzz run fuzz_target_1 -- \
  -runs=100000 -max_len=4096 -seed=42
```

Look for completion after 100,000 runs with no crash or assertion failure. Record the seed and toolchain. Preserve any failure file because the seed alone cannot recreate changes in the corpus or toolchain.

### 3. Replay one exact input

```bash
mkdir -p reports
printf 'a\nb\n' > reports/example.bin
cargo +nightly fuzz run fuzz_target_1 reports/example.bin -- -runs=1
```

A message that the tool executed a fixed input is expected. To reproduce a failure, substitute the artifact path printed by the fuzzer for `reports/example.bin`. Add the smallest failing case to the unit tests before fixing the bug.

### 4. Save the tool versions alongside the reports

```bash
rustc -Vv > reports/versions.txt
rustc +nightly -Vv >> reports/versions.txt
cargo +nightly install --list >> reports/versions.txt
valgrind --version >> reports/versions.txt
```

Keep the command, input and first diagnostic with these reports. Rerun the exact case after the fix, then repeat the unit tests and the bounded fuzz run.

Reference · [Rust Fuzz Book](https://rust-fuzz.github.io/book/cargo-fuzz/tutorial.html)
