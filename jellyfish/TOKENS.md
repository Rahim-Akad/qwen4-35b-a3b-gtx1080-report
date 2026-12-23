# Token statistics (OpenCode engine session)

**Task:** bioluminescent jellyfish in Three.js (single-file HTML) · **snapshot:** 2026-12-23 17:14

## 1. Sources

- **Engine DB:** `~\.local\share\opencode\opencode.db`, tables `session_v2` / `session_message`;
  per-message usage: `tokens.{input,output,reasoning,cache.{read,write}}` and timestamps
  `time.{created, firstToken, streamed, completed}` — the prefill/decode phases are computed from them.
- **Session:** `ses_d5cf75baaffdCLq6DowxHVK4rA` · "Bioluminescent jellyfish scene in Three.js" · **32 LLM calls** (32 with phase timestamps).
- **Engine monitor:** three panel screenshots (engine v0.1.73), window wider than the session — since 12:37, 256 engine requests.
- Generators: `%TEMP%\opencode\jf-tokens-{agg,md}.py`.

## 2. Session totals (row `session_v2`, at snapshot time)

| Metric | Tokens |
|---|---:|
| Incoming (input, uncached prompt) | **214 849** |
| Prompt side total (input + cache read + write) | 2 322 422 |
| Cache: read (reused prompt) | **2 107 573** |
| Cache: write | 0 |
| Share of prompt covered by cache | **90.7 %** |
| Outgoing (output) | **18 060** |
| Reasoning (model thinking) | 49 320 |
| Generation side (output + reasoning) | 67 380 |
| Average call | in 72 576 · cache read 65 862 · out 564 · reasoning 1 541 |

## 3. Time and speeds by phase

| Phase | Time | Speed |
|---|---:|---:|
| Compute-prefill window (created→firstToken), 32 calls | 1 616 426 ms ≈ 26.9 min | 133 t/s uncached-input |
| Decode stream (firstToken→streamed) | 1 410 910 ms ≈ 23.5 min | **47.8 t/s** (output+reasoning) |
| Tail (streamed→completed) | 18 169 ms ≈ 0.3 min | — |
| Total LLM-call time (created→completed) | 2 985 844 ms ≈ 49.8 min | — |
| Session wall clock (time_created→time_updated) | 3 461 676 ms ≈ 57.7 min | — |
| Cache-read throughput (prompt side / prefill window) | — | ≈ 1 437 tok/s |

> Speeds in the DB are derived from message timestamps; the monitor rows below are an
> independent engine measurement over the whole window since 12:37 (including service
> requests of other sessions).

## 4. Engine monitor data (window since 12:37, 256 requests — wider than the session)

| Metric | Value |
|---|---|
| Model / engine | qwen4-35b-a3b-omko-iq4-xs-sm61-turbo · v0.1.73 · 256K context |
| Decode run average | **48.6 t/s** |
| Prefill run average | **499 t/s** |
| Per request (avg) | 116 230 in · 1 270.1 out |
| Prompt reused | 95 % (252 of 256 requests reused part of the prompt) |
| Last request | 85 665 of 85 698 prompt tokens reused |
| Reused since start | 28 317 794 tokens (95 % of all prompt tokens) |
| Context fill | 33 % — 86k/256K: Cached 86k · Reading 0 · Answer 0 · Free 176k |
| VRAM | 7.0 / 8 GB · experts 1 223 (1.9 GB) · load 0 % |
| System RAM | 26.4 / 32 GB |
| GPU | 49 °C · power 46 W of 250 W (avg 120 W) · PCIe Gen3 x16, to GPU 0.0 MB/s |
| CPU / disk | CPU 4 % (14 cores · 28 threads) · disk read 0.0 / write 0.1 MB/s |
| Conversation cache | parked/restored 5/5 · parked memory 0.2/0.5 GB · last switch: restored 34 290 tokens, 37 min ago |

## 5. Cross-check: monitor vs DB

| Check | Calculation | Result |
|---|---|---|
| Decode | 67 380 decode tokens / 23.5 min stream | ≈ 47.8 t/s vs monitor 48.6 t/s |
| Compute-prefill | 214 196 uncached input / 26.9 min | ≈ 133 t/s vs monitor 499 t/s (the monitor counts prefill over the whole prompt, incl. cache restore) |
| Phases vs Σ LLM time | 26.9 + 23.5 + 0.3 = 50.8 min vs 49.8 min | consistent within the unfinished last call |
| Request count | 256 in the monitor vs 32 assistant calls of the session in the DB | the monitor window is wider |

## 6. Session aggregate vs per-call sum

| | input | output | reasoning | cache read |
|---|---|---|---|---|
| `session_v2` | 214 849 | 18 060 | 49 320 | 2 107 573 |
| Σ of 32 calls | 214 196 | 18 045 | 49 261 | 1 936 214 |
| Δ (unfinished/current call) | 653 | 15 | 59 | 171 359 |

## 7. Per-call breakdown (assistant messages)

| # | prefill, s | stream, s | input | output | reasoning | cache read |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 12.2 | 369.9 | 6 185 | 116 | 17 812 | 3 356 |
| 2 | 266.4 | 6.0 | 23 662 | 183 | 116 | 9 537 |
| 3 | 278.8 | 9.9 | 30 507 | 123 | 305 | 3 356 |
| 4 | 6.5 | 11.3 | 1 699 | 102 | 353 | 34 290 |
| 5 | 283.1 | 4.7 | 33 547 | 184 | 52 | 3 356 |
| 6 | 291.3 | 451.1 | 36 592 | 10 084 | 14 515 | 3 356 |
| 7 | 331.8 | 2.6 | 61 213 | 97 | 27 | 3 356 |
| 8 | 6.3 | 5.5 | 2 169 | 150 | 112 | 64 692 |
| 9 | 4.6 | 14.1 | 1 167 | 58 | 540 | 67 122 |
| 10 | 1.5 | 5.1 | 76 | 148 | 85 | 68 886 |
| 11 | 1.4 | 4.9 | 143 | 124 | 105 | 69 194 |
| 12 | 1.0 | 8.3 | 65 | 108 | 232 | 69 565 |
| 13 | 0.8 | 1.3 | 48 | 43 | 18 | 69 969 |
| 14 | 14.1 | 51.7 | 787 | 1 381 | 1 243 | 70 077 |
| 15 | 1.2 | 3.3 | 96 | 128 | 32 | 73 487 |
| 16 | 1.1 | 1.8 | 67 | 43 | 36 | 73 742 |
| 17 | 12.4 | 46.8 | 787 | 1 117 | 1 168 | 73 887 |
| 18 | 1.2 | 3.1 | 96 | 104 | 35 | 76 958 |
| 19 | 0.8 | 2.8 | 48 | 43 | 64 | 77 192 |
| 20 | 12.5 | 51.5 | 787 | 899 | 1 528 | 77 346 |
| 21 | 1.1 | 3.2 | 78 | 104 | 47 | 80 559 |
| 22 | 0.9 | 4.1 | 48 | 43 | 125 | 80 787 |
| 23 | 12.6 | 22.9 | 787 | 137 | 773 | 81 002 |
| 24 | 1.1 | 2.2 | 66 | 43 | 57 | 82 698 |
| 25 | 12.5 | 27.2 | 787 | 494 | 551 | 82 863 |
| 26 | 2.4 | 17.2 | 381 | 565 | 26 | 84 694 |
| 27 | 27.7 | 53.0 | 2 414 | 108 | 2 358 | 85 071 |
| 28 | 7.2 | 5.3 | 2 789 | 106 | 159 | 87 481 |
| 29 | 4.8 | 9.7 | 1 267 | 75 | 360 | 90 534 |
| 30 | 7.8 | 8.3 | 2 978 | 133 | 221 | 92 235 |
| 31 | 7.5 | 144.4 | 2 860 | 1 002 | 6 206 | 95 566 |
| 32 | 1.7 | 58.0 | 0 | 0 | 0 | 0 |
