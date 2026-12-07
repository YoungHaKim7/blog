---
title: leaks_instruments_profiling_macOS_basic002
published: 2026-12-06
description: ''
image: ''
tags: [Instruments, macOS, profiling, leak]
category: 'rust_Debugging_profiling'
draft: false 
lang: ''
---

# **Leaks** template

- Good focus — the **Leaks** template is the right tool for exactly the kind of bug your `shared`/`metal-cpp-rs` layer can produce (manual `objc_retain`/`objc_release` via `Strong<T>`). Here's the detailed process, plus the blind spots you need to know about before trusting its output.

### Zero-cost quick alternative: the `leaks` CLI

For a fast pass without Instruments:

```fish
env MallocStackLogging=1 leaks -atExit -- ./target/debug/lighting
```

(`env` because fish doesn't do `VAR=1 cmd` prefixes.) On exit it prints `0 leaks for 0 total leaked bytes` or a per-class list with allocation stacks. It's a good first check; Instruments adds the *timeline* — i.e., *when* the leak appears relative to startup.


## 1. What Leaks actually detects (and what it doesn't)

Leaks periodically **pauses your process and does a reachability scan**: it walks from GC-like roots (thread stacks, registers, globals) through every allocated block. Anything allocated but *not reachable* from any root is a leak.

That definition implies two important blind spots:

- **Still-reachable garbage won't appear.** A growing `Vec` you never clear, an ever-expanding cache, a retain cycle, per-frame objects piling up in a long-lived autorelease pool — all *reachable*, so Leaks reports nothing while your memory graph climbs. For growth, you need the **Allocations** template (section 6).
- **It's point-in-time.** An object that is mid-flight (e.g. autoreleased but its pool hasn't drained yet) at the moment of a snapshot can show up as a false positive. Trust trends across snapshots, not a single one.

In your codebase the failure modes map cleanly onto this:
- **Under-retain / missing `Drop`** (`Strong` forgotten via `into_raw()` without release, `from_retain` on a `+1` that you never drop) → *leak*.
- **Over-retain of a `+0` (autoreleased) return wrapped with `from_transfer`** → over-*release*, which crashes instead — Leaks won't catch that, Time Profiler/lldb will.
- **Allocating ObjC objects with no autorelease pool active** → the runtime prints the classic `... autoreleased with no pool in place — just leaking` warning and those objects appear as mass leaks. Your fixed `shared` crate wraps each frame in `autoreleasepool(...)`, so per-frame `commandBuffer()`, drawables, `NSString`s drain every frame — a leak there is a genuine bug.

## 2. Recording — GUI

1. Open Instruments (`open -a Instruments`) → template **Leaks**. (Full Xcode required; the CLI-tools-only install doesn't ship Instruments.)
2. Target selector (left of the Record button) → **Choose Target… → Other…** → `learn-metal-rust-main/target/debug/lighting`. A plain cargo binary is fine, no `.app` bundle needed. Dev profile binaries carry debug symbols; for release builds add `debug = "line-tables-only"` under `[profile.release]`.
3. Record (⌘R). Let it run **long enough**: the leak scan runs on a snapshot interval (default ~10 s, configurable in the record options sidebar). A few hundred frames is ideal — quit with ESC, then Stop.
4. Save the `.trace` if you want to compare after code changes.

## 3. Recording — CLI

```fish
cd ~/Downloads/learn-metal-rust-main

xcrun xctrace record --template 'Leaks' \
    --output lighting_leaks.trace --time-limit 120s \
    --launch -- target/debug/lighting

open lighting_leaks.trace
```

## 4. Reading the results

- **Timeline (top):** two tracks — *Memory Usage* (the shape matters: a plateau is healthy; a sawtooth that trends upward is growth) and *Leaks* (snapshot markers; each shows how much was unreachable at that moment).
- **Leaks table (bottom):** rows grouped by class/size — e.g. `NSString`, `MTLBuffer`, `Malloc 48 bytes`. Columns: leak count, total size. Sort by size.
- **Expand a row** to get:
  - *Statistics*: aggregate per class.
  - *Call Trees / Responsible Caller*: the allocation stack. Set the call-tree filters in the detail sidebar — **Hide System Libraries** + **Invert Call Tree** — so the bottom frame lands in `shared::…` or `lighting::…` instead of inside the Metal framework. Double-click jumps to your Rust source.
  - *Extended Detail*: address, timestamp, exact bytes, full stack.
- **Interpretation for your stack:** leaked `MTLLibrary`/`MTLRenderPipelineState`/`MTLBuffer` = a `Strong<T>` that never got dropped or was `mem::forget`-ed; leaked `Malloc` blocks under `_ZN…` symbols = Rust heap that was never freed (rare, since `Box`/`Vec` free on drop — check for `into_raw`/`mem::forget` paths).

## 5. Zero-cost quick alternative: the `leaks` CLI

For a fast pass without Instruments:

```fish
env MallocStackLogging=1 leaks -atExit -- ./target/debug/lighting
```

(`env` because fish doesn't do `VAR=1 cmd` prefixes.) On exit it prints `0 leaks for 0 total leaked bytes` or a per-class list with allocation stacks. It's a good first check; Instruments adds the *timeline* — i.e., *when* the leak appears relative to startup.

## 6. When Leaks finds nothing but memory still grows → Allocations

This is the template for reachable growth:

1. Record with the **Allocations** template, same target.
2. Let it settle for ~100 frames, press **Mark Generation** (the A/B/C buttons).
3. Run several hundred more frames, mark again.
4. Switch the table filter to **Created & Persistent** between the marks. Whatever appears now with a count proportional to frames run — `NSCFString`, `Malloc 16 bytes`, `CAMetalDrawable` — is your per-frame accumulation.
5. For an ObjC class, select a sample instance and look at its **reference history** (retain/release/autorelease events with the stack of each) — that pinpoints exactly who forgot the release, and also reveals retain cycles that Leaks can't see.

The Xcode **Memory Graph Debugger** (attach Xcode to the running process → Debug Memory Graph) is the other cycle-hunting tool; it's clunkier for cargo binaries but excellent at showing live object graphs and cycles.

## 7. Practical tips

- Compare snapshots: a leak count that **grows every snapshot** is real; a constant one-time total (e.g. your shader library's `NSString` source) usually isn't.
- Run 2–3 sessions before fixing — transient false positives are common.
- Expected baseline in your samples: startup allocations (library, pipeline, buffers) stay reachable and never show; per-frame objects should stay flat thanks to the per-frame pool. Anything that grows linearly with frames is the bug.
- If the window won't even stay open long enough to profile, fix the crash first (previous session's selector fixes), since Leaks snapshots need a live process.

If you record a trace and paste what the top leak rows look like, I can help you map them back to the exact `Strong`/`Ref` lifetime bug in the code.

# `.cargo/config.toml`

- That line is the right first setting — leak tooling only needs symbol names + file:line, so `line-tables-only` is enough (full `debug = true` only adds variable/type info, useful for the debugger, not for `leaks`). Two more release-profile settings matter:
- If you contribute to Xilem on Linux or macOS, we recommend using `split-debuginfo` in your `.cargo/config.toml` file to reduce the size of the target/ folder:
  - https://github.com/linebender/xilem

```toml
[profile.release]
debug = "line-tables-only"   # function names + file:line for symbolication
split-debuginfo = "packed"   # emit target/release/lighting.dSYM
strip = "none"               # never strip the symbol table
```

- **`split-debuginfo = "packed"`** — on macOS the default is `unpacked`, which keeps debug info in the `.o` files under `target/release/deps/` and references them from the binary. Symbolication then only works while those exact paths still exist. `packed` runs `dsymutil` and produces a real `.dSYM` bundle next to the binary, which `leaks`, `atos`, and Instruments all find reliably — worth it if you copy the binary anywhere or clean between runs.
- **`strip = "none"`** — the Cargo default is already `none`, but plenty of project templates set `strip = true` or `strip = "symbols"` for release. If that's on, even function names disappear from backtraces.

Things you **don't** need to touch: `opt-level`, `lto`, `codegen-units`, `panic`. Leak detection is orthogonal to optimization — keep the real release configuration so you're testing the build you'll ship. (Only caveat: heavy inlining shortens stacks; if they get unreadable, temporarily drop to `opt-level = 1`, but don't diagnose leaks in a build you wouldn't ship.)

The build settings only half the story — readable leak stacks need the malloc stack log **at launch time**, which is an env var, not a Cargo setting:

```bash
xctrace record --template Leaks --launch -- \
  env MallocStackLogging=1 ./target/release/lighting
```

Without `MallocStackLogging=1`, Leaks still finds the leaked blocks but shows no creation backtraces, which makes the whole exercise pointless. Add `MallocStackLoggingNoCompact=1` too if you're running long sessions and want the full alloc/free history.

# error fix

- Two things went wrong: the authorization prompt got empty credentials (pressing Enter at both prompts = denied, hence `-60007`), and without that authorization xctrace can't attach to the process it launched. Don't fight the prompt — pre-authorize the machine once, exactly the way Xcode's first launch does:

## 1. Permanent fix (recommended)

```fish
sudo DevToolsSecurity --enable
sudo dscl . -append /Groups/_developer GroupMembership gy
```

- `DevToolsSecurity --enable` switches on developer-mode authorization (it's what Xcode normally does on first run).
- The second command puts your user `gy` into the `_developer` group, whose members are allowed to analyze other processes without being prompted.

Verify group membership, then re-run the recording:

```fish
id -Gn gy | grep -o _developer   # should print _developer
xcrun xctrace record --template 'Leaks' --output lighting_leaks.trace \
    --time-limit 120s --launch -- target/release/lighting
```

No prompt should appear now.

## 2. If it still prompts

Fill the prompt in correctly — both fields must actually be typed (the password shows **nothing** while typing; that's normal):

- `Username (gy):` → type `gy`
- `Password:` → type your login password, Enter

Your last attempt sent empty input to both prompts, which is a guaranteed `-60007`.

## 3. Last resort

`sudo` bypasses the right entirely:

```fish
sudo xcrun xctrace record --template 'Leaks' --output lighting_leaks.trace \
    --time-limit 120s --launch -- target/release/lighting
```

It works, but then the app itself runs as root — fine for a quick look, not as your routine.

## 4. One security note

In the earlier attempt, a password-looking string was typed into the **Username** prompt (and pasted into this chat in the terminal output). If that was your real login password, consider changing it — it's good hygiene after any credential lands somewhere you didn't intend, like a chat log.

After step 1, the Leaks recording should attach cleanly; when it finishes, `open lighting_leaks.trace` and check the Leaks table as described earlier.
