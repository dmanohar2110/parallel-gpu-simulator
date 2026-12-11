# A Deterministic Parallel Simulator of a Coherent Multi-SM GPU

**Devika Manohar** (dmanohar) · **Barbara Zhuo** (jiayizhu)
15-418 Final Project, Fall 2026

## Summary

We built a cycle-level simulator of a multi-SM GPU memory system (SMs, crossbar, L2 slices and DRAM) and an OpenMP version of it that runs the SMs and L2 slices on separate threads. The parallel version gives exactly the same results as the sequential one, on every run and at every thread count. On the 8-core GHC machines it reaches up to about 1.6× speedup, and we found that synchronizing every simulated cycle is the main limit.

- **Final report:** [link]
- **Poster:** [link]

## What we built

**Simulated hardware**

| Component | What it models |
| --- | --- |
| SM | 32-thread warps, round-robin warp scheduler, coalescer, write-through L1, MSHRs |
| Crossbar | Fixed latency, one mailbox per (sender, receiver) pair |
| L2 slice | Write-back, write-allocate, MSHRs, handles atomics |
| DRAM | One channel per slice, banks with open rows, FIFO request queue |

Coherence is GPU-style: at a fence, a warp waits for its stores to be acknowledged and then the SM's L1 is invalidated. We model timing only, not data values.

**Sequential engine (golden model).** Each component lives in its own folder with `init` and `tick` functions, following [CADSS](https://github.com/bprail/cadss_public). Components never call each other directly. They only talk through crossbar messages. Each cycle, the engine ticks every SM, then every L2 slice, then delivers messages.

**Parallel engine (lockstep).** Components are assigned to threads round robin. Each cycle, every thread ticks its own components, waits at a barrier, delivers messages to its components, and waits at a second barrier.

**Determinism.** Every sender-receiver pair has its own mailbox, so no locks are needed. Each receiver keeps an inbox sorted by (arrival cycle, sender, sequence number), which is the same order the sequential engine uses.

**Checker.** Each run writes a results file with only simulated values: cycles, instruction count, L1/L2/DRAM hit and miss counts, and an event hash that changes if any instruction finishes on a different cycle or any slice handles requests in a different order.

## Results (GHC, Intel i7-9700, 8 cores)

**Correctness:** all 56 parallel runs matched the sequential results exactly, including the event hash.

**Median time (s) and best speedup over the sequential engine:**

| Trace | Sequential | 1 thread | 2 threads | 4 threads | 8 threads | Best speedup |
| --- | --- | --- | --- | --- | --- | --- |
| stream | 0.660 | 0.821 | 0.602 | 0.479 | 0.553 | 1.38× (4 threads) |
| strided | 0.574 | 0.651 | 0.475 | 0.377 | 0.367 | 1.57× (8 threads) |
| gather | 21.35 | 22.61 | 17.42 | 14.78 | 14.13 | 1.51× (8 threads) |
| mixed | 0.456 | 0.541 | 0.386 | 0.288 | 0.303 | 1.58× (4 threads) |

**What limits speedup:** each simulated cycle has very little work but still needs two barriers. At 8 threads, threads spend 51–74% of their time waiting at barriers (74% for gather, which runs 3.26M simulated cycles, or about 6.5M barriers).

## Building and running

Requires g++ with OpenMP, CMake 3.10+ and Python 3.

```bash
cmake -B build -S .
cmake --build build -j

# generate the synthetic traces
python3 tools/gen_traces.py --all -s 16 -w 32 -i 50 -d traces

# sequential run
./gpusim -c configs/ghc.config -t traces/stream.trace -m S -o outputs/seq.txt

# parallel run with 8 threads
./gpusim -c configs/ghc.config -t traces/stream.trace -m P -n 8 -o outputs/par8.txt

# check that the two match
python3 tools/compare_runs.py outputs/seq.txt outputs/par8.txt
```

**Scripts**
- `scripts/run_tests.sh [config] [max_threads]` runs every trace sequentially and in parallel at 1, 2, 4, ... threads and checks that all results files are identical.
- `scripts/sweep.sh [config] [threads list] [csv]` runs the performance sweep and writes per-thread work and barrier times to a CSV.

Configs use the CADSS format `__section -flag value` (see `configs/ghc.config` and `configs/tiny.config`).

## Repository layout

```
engine/        sequential and parallel engines, main
sm/            SM, warp scheduler, coalescer
cache/         cache array used by L1 and L2
l2/            L2 slice
dram/          DRAM channel
interconnect/  crossbar and mailboxes
trace/         trace reader
common/        config parser, messages, timers
configs/       simulated GPU configs
traces/        hand-written test traces
tools/         trace generator, results checker
scripts/       correctness tests and performance sweep
```

## Future work

- **Lookahead:** every message takes at least 8 cycles to cross the crossbar, so threads could simulate 8 cycles on their own between barriers. That means up to 8× fewer barriers, with results that still match exactly.
- **Load balancing:** assign components to threads by measured work instead of round robin.
- **Relaxed synchronization:** let threads run a few cycles apart and measure how far the results drift from the golden model.
