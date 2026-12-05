---
title: instruments_profiling_macOS_basic001
published: 2026-12-05
description: ''
image: ''
tags: [profiling, trace, macOS, Instruments]
category: 'rust_Debugging_profiling'
draft: false 
lang: ''
---

# link

- [(macOS전용)learn-metal-rust로 profiling연습](https://github.com/YoungHaKim7/learn-metal-rust)

<hr />

# profiling with Instruments on macOS

- Here's a detailed walkthrough of profiling with Instruments on macOS — tailored to your Metal + Rust setup (the `learn-metal-rust` samples), since that's the interesting case for you.

## 1. What you need

- **Instruments ships inside full Xcode**, not the Command Line Tools: `/Applications/Xcode.app/Contents/Applications/Instruments.app`. If you only installed CLTs, install Xcode (Metal templates also require it).
- Launch it via Spotlight, `open -a Instruments`, or Xcode → *Open Developer Tool → Instruments*.
- The old `instruments` CLI was **removed** from Xcode years ago — the replacement is `xcrun xctrace`. Everything scriptable goes through that.
- Debug symbols: your dev-profile binaries (`target/debug/lighting`) already carry debug info. For release profiling, add this to the workspace `Cargo.toml`, otherwise the call tree is unreadable:

```toml
[profile.release]
debug = "line-tables-only"   # or debug = true
```

## 2. The templates that matter for your project

Run `xcrun xctrace list templates` to see what your Xcode offers. The relevant ones:

| Template | What it tells you |
|---|---|
| **Time Profiler** | Where CPU cycles go: samples stacks (~1 ms interval). Use this first, always. |
| **Metal System Trace** | The GPU one: vertex/fragment/compute stage timings, command-buffer lifecycle, CPU–GPU semaphore waits, drawable present/pacing, bandwidth. |
| **Allocations / Leaks** | Heap growth and ObjC over-retains — useful for your per-frame autorelease-pool churn (`commandBuffer`, drawables, `NSString`s). |
| **System Trace** | Thread states (running/blocked/waiting), syscalls, scheduler decisions. |
| **Hangs** | Main-thread unresponsiveness — less relevant for your hand-pumped loop. |

## 3. Recording — GUI way

1. Instruments → choose template (e.g. **Time Profiler**).
2. In the target selector (left of the Record button), pick **Choose Target… → Other…** and navigate to `learn-metal-rust-main/target/debug/lighting`. Plain binaries work fine; you don't need an `.app` bundle.
3. Record (⏸/⏺ button or ⌘R). Your window opens — interact for 10–30 s, press ESC, then Stop.
4. The `.trace` document stays open; save it (`⌘S`) if you want to compare runs later.

## 4. Recording — CLI way (often nicer for cargo binaries)

```fish
cd ~/Downloads/learn-metal-rust-main

# CPU pass — quits automatically when you close the window (ESC), or use --time-limit
xcrun xctrace record --template 'Time Profiler' \
    --output lighting_cpu.trace --time-limit 30s \
    --launch -- target/debug/lighting

# GPU pass
xcrun xctrace record --template 'Metal System Trace' \
    --output lighting_gpu.trace --launch -- target/debug/lighting

# Attach to an already-running process instead:
xcrun xctrace record --template 'Time Profiler' --attach lighting --time-limit 20s

# Open results
open lighting_cpu.trace
```

## 5. Reading the results

**Time Profiler:**
- Bottom pane = call tree ("Heaviest Stack Traces by Weight"). Enable in the detail-pane sidebar: *Separate by Thread*, *Hide System Libraries*, *Invert Call Tree*, *Flatten Recursion* — these four filters turn noise into a shortlist instantly.
- Switch the display to **Flame Graph** (display selector at the top of the detail pane) for the width = cost view.
- Rust symbols appear as `_ZN8lighting…`-style mangled names; the crate/function path is still readable. If you export data (`xcrun xctrace export --input lighting_cpu.trace --toc`, then `--xpath`), `rustfilt` demangles it.
- Important mental model: sampling shows **on-CPU time only**. Your samples spend most of their life blocked in `nextEventMatchingMask:untilDate:…` waiting for events — so low CPU in the profiler is *expected*, not a bug.

**Metal System Trace:**
- Top tracks = CPU (command encoding, commit), middle = **GPU** (per-encode vertex/fragment timings, utilization), plus tracks for semaphore waits, resource commands, and `presentDrawable` pacing.
- For a 36-vertex cube the GPU will be ~0% busy — the interesting rows are the **CPU↔GPU synchronization** ones: `nextDrawable` blocking on the swapchain semaphore, command-buffer commit→scheduled→completed latency, and frame cadence. That's where frame-pacing problems live.
- On Apple Silicon, first use of GPU counters triggers a one-time admin prompt to install GPU profiling support.

## 6. Two complements worth knowing

- **Metal HUD** for a cheap live frame readout without any recording: `env METAL_HUD=1 ./target/debug/lighting` (note: fish doesn't support `VAR=1 cmd` syntax, hence `env`).
- **`.gputrace` capture** (which your `10_frame_debugging` sample already does via `MTLCaptureManager`) opens in **Xcode's** GPU frame debugger — that's per-frame shader/draw inspection, while Instruments is time-series profiling. Use both: Instruments to find *which frames/seconds* are slow, Xcode capture to see *why* inside one frame.

## 7. Practical workflow

1. Time Profiler → confirm nothing unexpected burns CPU per frame.
2. Allocations → mark a generation (`Mark Generation` button), let it run a few hundred frames, mark another — growth between generations = leak (e.g. an unbalanced `retain` or missing autorelease pool).
3. Metal System Trace → check pacing and sync stalls.
4. Save traces, change one thing in the code, re-record, compare side by side.

- If you tell me what specifically feels slow or suspicious (startup, frame rate, memory growth), I can suggest which template and filters will isolate it fastest.
