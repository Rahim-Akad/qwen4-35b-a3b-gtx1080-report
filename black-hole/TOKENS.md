# Token statistics (OpenCode engine session)

**Session:** `ses_d5dba4f7bffdWmrbf6Z9yJy1nd` · **snapshot:** 2026-12-23 14:08 · **source:** `~\.local\share\opencode\opencode.db` (tables `session_v2`, `session_message`; `opencode.log` contains only plugin loading — usage lives in SQLite)

## Session totals (row `session_v2`, at snapshot time)

| Metric | Tokens |
|---|---:|
| Incoming (input, uncached prompt) | 110 307 |
| Outgoing (output) | 44 228 |
| Reasoning (model thinking) | 111 374 |
| Cache: read (prompt reused from cache) | 14 548 316 |
| Cache: write | 0 |
| **Prompt side (prefill: input + cache read + write)** | **14 658 623** |
| **Generation side (decode: output + reasoning)** | **155 602** |
| Share of prompt covered by cache | 99.25 % |
| Cost (in DB) | 0.0 |

## Model calls and time

| Metric | Value |
|---|---:|
| Assistant messages (LLM calls) | 110 |
| Of those with full timestamps | 109 |
| Total LLM-call time (created→completed) | 3 833 506 ms ≈ 63.9 min |
| Full session wall clock (time_created→time_updated) | 4 475 754 ms ≈ 74.6 min |
| Average call | 35.2 s |
| Min / max call | 2.5 s / 633.2 s |
| Cache-read throughput (prompt side / Σ LLM time) | ≈ 3 824 tok/s |
| Effective decode stream ((output+reasoning) / Σ LLM time) | ≈ 40.6 tok/s |
| Output-only tok/s | ≈ 11.5 tok/s |

> Caveat: the engine writes only `time.created`/`time.completed` per message — there is no TTFT/prefill split inside a call in the DB; the measured phase speeds come from monitoring (section below). `cache.write = 0` — the provider router does not report writes, only reads.

## Engine monitoring data (snapshot 2026-12-23)

Engine: `qwen4-35b-a3b-omko-iq4-xs-sm61-turbo` · context 256K · engine v0.1.73 ·
NVIDIA GeForce GTX 1080: VRAM 6.9/8 GB, 1 223 experts cached (1.9 GB), 55 °C,
power 60 W of a 250 W limit (avg 108 W) · PCIe Gen3 x16, to GPU 25 MB/s ·
CPU 15 % (14 cores · 28 threads) · RAM 26.9/32 GB · disk read 1.3 / write 39.8 MB/s.

| Metric | Value |
|---|---|
| Decode run average | 48.8 t/s (min 31.6 · max 70.9) |
| Prefill run average | 344 t/s (min 42 · max 593) |
| Per request | 138 107 in · 1 277.6 out |
| Prompt reused | 99 % (126 of 128 requests) |
| Reused since start | 17 564 409 tokens (99 % of all prompt tokens) |
| Last request | 204 762 of 205 236 prompt tokens reused |
| Context fill | 79 % — 206k/256K cached, 56k free |
| Conversation cache | parked 0/2 · their memory 0.1/0.5 GB · parked/restored 1/1 · restore 9 637 tokens, 1.3 h ago |
| Requests since 12:37 | 128 |

## Cross-check: monitoring vs DB

| Check | Calculation | Result |
|---|---|---|
| Pure decode time | 155 602 decode tokens / 48.8 t/s | ≈ 53.1 min |
| Pure prefill time (compute) | 110 307 uncached input / 344 t/s | ≈ 5.3 min |
| Sum vs Σ LLM time (DB) | 53.1 + 5.3 = 58.4 min vs 63.9 min | ≈ 91 % explained; the rest — planning/stream pauses |
| The "3 824 tok/s" row above | 14 658 623 prompt side / Σ LLM time | this is cache-read throughput (KV restore), not compute-prefill (344 t/s) |
| Request count | 128 in monitoring vs 110 assistant calls of the session in the DB | the monitoring window is wider than the session (since 12:37, incl. service requests) |

## Cross-check: session aggregate vs per-call sum

| | input | output | reasoning | cache read |
|---|---|---|---|---|
| `session_v2` | 110 307 | 44 228 | 111 374 | 14 548 316 |
| Σ of 110 calls | 109 045 | 42 103 | 109 967 | 14 036 727 |
| Δ (unfinished/current call) | 1 262 | 2 125 | 1 407 | 511 589 |

## Per-call breakdown (assistant messages)

| # | duration, s | input | output | reasoning | cache read |
|---:|---:|---:|---:|---:|---:|
| 1 | 21.4 | 9 561 | 48 | 29 | 0 |
| 2 | 11.4 | 2 612 | 44 | 1 | 9 637 |
| 3 | 4.5 | 243 | 52 | 73 | 12 293 |
| 4 | 478.0 | 116 | 59 | 24 593 | 12 660 |
| 5 | 50.7 | 24 673 | 28 | 30 | 12 772 |
| 6 | 33.2 | 20 | 1 700 | 234 | 37 502 |
| 7 | 27.5 | 33 | 173 | 1 175 | 39 455 |
| 8 | 6.7 | 34 | 163 | 122 | 40 835 |
| 9 | 10.0 | 34 | 299 | 193 | 41 153 |
| 10 | 10.6 | 34 | 388 | 147 | 41 678 |
| 11 | 6.1 | 34 | 64 | 158 | 42 246 |
| 12 | 6.6 | 367 | 185 | 50 | 42 501 |
| 13 | 7.2 | 34 | 64 | 219 | 43 102 |
| 14 | 86.7 | 395 | 288 | 3 809 | 43 418 |
| 15 | 4.7 | 190 | 101 | 43 | 47 909 |
| 16 | 29.9 | 34 | 312 | 1 246 | 48 242 |
| 17 | 6.7 | 34 | 346 | 27 | 49 833 |
| 18 | 37.1 | 34 | 64 | 1 735 | 50 239 |
| 19 | 223.0 | 385 | 731 | 11 384 | 52 071 |
| 20 | 25.5 | 31 | 62 | 1 147 | 64 570 |
| 21 | 94.4 | 380 | 1 561 | 3 082 | 65 809 |
| 22 | 18.8 | 32 | 112 | 767 | 70 831 |
| 23 | 75.8 | 33 | 63 | 2 597 | 71 741 |
| 24 | 633.2 | 137 | 7 612 | 24 593 | 74 433 |
| 25 | 121.2 | 32 240 | 57 | 127 | 74 566 |
| 26 | 106.1 | 126 | 7 384 | 32 | 106 989 |
| 27 | 4.9 | 22 | 27 | 166 | 114 530 |
| 28 | 22.1 | 1 118 | 503 | 403 | 114 744 |
| 29 | 8.0 | 31 | 62 | 14 | 116 767 |
| 30 | 5.5 | 77 | 61 | 112 | 116 873 |
| 31 | 20.2 | 6 474 | 42 | 232 | 117 122 |
| 32 | 7.2 | 23 | 96 | 98 | 123 869 |
| 33 | 10.1 | 47 | 225 | 56 | 124 085 |
| 34 | 10.9 | 43 | 209 | 143 | 124 412 |
| 35 | 8.5 | 131 | 79 | 138 | 124 806 |
| 36 | 2.8 | 87 | 41 | 12 | 125 153 |
| 37 | 110.5 | 783 | 531 | 3 790 | 125 292 |
| 38 | 9.9 | 23 | 497 | 38 | 130 395 |
| 39 | 5.8 | 23 | 263 | 36 | 130 952 |
| 40 | 5.6 | 23 | 199 | 57 | 131 273 |
| 41 | 11.2 | 23 | 511 | 75 | 131 551 |
| 42 | 3.3 | 23 | 59 | 65 | 132 159 |
| 43 | 5.8 | 631 | 68 | 40 | 132 305 |
| 44 | 3.7 | 82 | 59 | 47 | 133 043 |
| 45 | 10.1 | 616 | 175 | 158 | 133 121 |
| 46 | 7.4 | 23 | 160 | 75 | 134 069 |
| 47 | 6.8 | 45 | 79 | 23 | 134 326 |
| 48 | 3.2 | 87 | 41 | 37 | 134 472 |
| 49 | 66.5 | 783 | 102 | 2 304 | 134 636 |
| 50 | 26.2 | 23 | 205 | 765 | 137 824 |
| 51 | 3.4 | 121 | 41 | 38 | 138 816 |
| 52 | 53.8 | 783 | 141 | 1 681 | 139 015 |
| 53 | 6.1 | 23 | 160 | 124 | 141 619 |
| 54 | 13.1 | 23 | 205 | 171 | 141 925 |
| 55 | 3.3 | 121 | 41 | 32 | 142 323 |
| 56 | 85.9 | 783 | 1 602 | 2 080 | 142 516 |
| 57 | 12.6 | 3 718 | 64 | 144 | 143 295 |
| 58 | 36.7 | 416 | 204 | 1 372 | 147 220 |
| 59 | 6.5 | 23 | 150 | 127 | 149 211 |
| 60 | 14.8 | 23 | 205 | 210 | 149 510 |
| 61 | 3.8 | 121 | 41 | 38 | 149 947 |
| 62 | 39.1 | 783 | 167 | 1 005 | 150 146 |
| 63 | 22.8 | 23 | 521 | 26 | 152 100 |
| 64 | 10.1 | 260 | 41 | 264 | 152 669 |
| 65 | 18.6 | 783 | 42 | 185 | 153 233 |
| 66 | 34.5 | 785 | 41 | 912 | 154 242 |
| 67 | 55.5 | 783 | 362 | 1 666 | 155 979 |
| 68 | 17.8 | 23 | 80 | 741 | 158 789 |
| 69 | 14.4 | 23 | 128 | 529 | 159 632 |
| 70 | 16.7 | 23 | 176 | 82 | 160 311 |
| 71 | 38.2 | 61 | 120 | 1 678 | 160 591 |
| 72 | 6.6 | 23 | 157 | 139 | 162 449 |
| 73 | 7.5 | 23 | 271 | 100 | 162 767 |
| 74 | 105.3 | 397 | 179 | 575 | 162 786 |
| 75 | 26.7 | 115 | 249 | 946 | 163 936 |
| 76 | 10.5 | 23 | 491 | 71 | 165 245 |
| 77 | 5.1 | 23 | 123 | 87 | 165 829 |
| 78 | 2.5 | 23 | 48 | 31 | 166 061 |
| 79 | 4.7 | 96 | 120 | 44 | 166 162 |
| 80 | 21.2 | 23 | 179 | 329 | 166 421 |
| 81 | 15.7 | 76 | 230 | 457 | 166 951 |
| 82 | 10.6 | 712 | 287 | 108 | 167 023 |
| 83 | 37.7 | 23 | 244 | 136 | 168 129 |
| 84 | 3.7 | 134 | 40 | 33 | 168 531 |
| 85 | 36.2 | 781 | 260 | 736 | 168 737 |
| 86 | 11.3 | 23 | 212 | 91 | 170 513 |
| 87 | 42.1 | 121 | 854 | 816 | 170 838 |
| 88 | 30.9 | 767 | 911 | 82 | 172 628 |
| 89 | 36.1 | 1 040 | 50 | 921 | 173 391 |
| 90 | 11.7 | 282 | 138 | 24 | 175 401 |
| 91 | 101.2 | 88 | 2 960 | 50 | 175 844 |
| 92 | 15.0 | 3 038 | 80 | 129 | 175 928 |
| 93 | 6.9 | 27 | 223 | 52 | 179 174 |
| 94 | 7.5 | 27 | 87 | 163 | 179 475 |
| 95 | 5.0 | 27 | 127 | 23 | 179 751 |
| 96 | 4.6 | 27 | 105 | 50 | 179 927 |
| 97 | 4.3 | 27 | 106 | 40 | 180 108 |
| 98 | 5.0 | 27 | 71 | 61 | 180 280 |
| 99 | 5.0 | 260 | 53 | 34 | 180 438 |
| 100 | 6.6 | 120 | 151 | 20 | 180 784 |
| 101 | 11.3 | 114 | 308 | 24 | 181 074 |
| 102 | 29.4 | 57 | 124 | 916 | 181 519 |
| 103 | 11.0 | 92 | 104 | 251 | 182 615 |
| 104 | 14.2 | 183 | 109 | 408 | 183 061 |
| 105 | 46.8 | 562 | 107 | 693 | 183 760 |
| 106 | 44.3 | 2 279 | 115 | 990 | 185 121 |
| 107 | 10.7 | 99 | 426 | 18 | 188 504 |
| 108 | 7.7 | 34 | 65 | 23 | 189 046 |
| 109 | 50.7 | 4 463 | 953 | 694 | 189 167 |
| 110 | — | 0 | 0 | 0 | 0 |
