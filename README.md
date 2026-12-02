# Tiny Checkers Engine (4 KB Python)

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/MakeFunWithSuuto/tiny-checkers-01-run-20261201-202612022024/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/MakeFunWithSuuto/tiny-checkers-01-run-20261201-202612022024/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A deterministic 8x8 English draughts engine in **4,094 bytes** of Python 3.13 (standard library only), built for [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Architecture

- **36-bit ghost-square bitboard**: Constant-shift diagonal move and multi-jump capture generation (`<<4, <<5, >>4, >>5`) with exact 180-degree perspective flip.
- **Dual-16H Hybrid Pair-Net NNUE**: 120 sparse piece-square features -> 16 hidden units per perspective (8 SCReLU + 4 Pairwise units) across 4 material-phase output buckets, trained via 5-bit QAT on 1.9M self-play positions with exact endgame tablebase adjudication.
- **16-bit SWAR accumulator**: All 32 hidden units are maintained incrementally in a single Python integer and unpacked via `struct.Struct("<32H").unpack(x.to_bytes(64, "little"))` into pre-multiplied SCReLU and pairwise lookup tables (~142k NPS on 1-CPU Python 3.13).
- **Deterministic PVS search**: Strictly node-budgeted iterative deepening (zero wall-clock dependence for byte-for-byte replay), aspiration windows, transposition table with mate-ply adjustment, reverse futility pruning, late move reductions, killer/history ordering, single-reply extensions, and capture quiescence search.
- **Packing**: Compressed from readable UTF-8 source (`bot_src.py`, with spatial rank-delta ASCII weights) via `makefun compress`.

## Grade locally

```bash
makefun grade-local --kit . --bot <this-repo> --driver docker
```
