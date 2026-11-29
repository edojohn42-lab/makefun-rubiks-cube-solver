# Exact-P1 Distance-Ball G1-Sandwich WASM Solver

A deterministic Rubik's Cube solver for make.fun's "Build the best Rubik's Cube solver" bounty ($175).

**Local practice score: 822,408** (kit grade-local, two runs byte-identical) — level with the leaderboard's best on 8 of the 10 practice cubes.

## How it works

- **Exact phase-1** IDA* over the (twist, flip, slice) coordinates with full pairwise pruning tables, searched across orientations with a two-sided **G1-Sandwich** and 0..5-move tails.
- An **exact phase-1 distance ball** in the WASM core: every state within 7 moves of solved (13.2M states, split hash) probed only at nodes that survive all three pairwise tables — this collapses the bound-13 trees 5–8× versus plain IDA*.
- **Exact phase-2** meet-in-the-middle BFS finish.
- The search core is hand-written C compiled to WebAssembly (`core.wasm`, ~19M nodes/sec); budgets are node counts only, never clocks, so output is byte-identical across runs.
- Proof bookkeeping: a completed pass in an orientation proves no shorter total exists there, so later hunts skip it.

Runs as `node /bot/main.ts`: 10 cubes, 60 s wall, 512 MB. Repo is ~57 KB.

## Layout

- `main.ts` — host: staging, budget allocation, I/O
- `core.wasm` — WASM search core (compiled from C)
- `LICENSE` — MIT
