# Tokens for the "Clockwork lighthouse" task

Snapshot taken while the report was being written (session active — the numbers are a moving moment: every next LLM call adds rows to the same counters).

## 1. Sources

- **Engine DB** `~\.local\share\opencode\opencode.db`, tables `session_v2` / `session_message` (per-message signature: `time.created → firstToken → streamed → completed`, `tokens.{input,output,reasoning,cache.{read,write}}`). Session `ses_d5d66b020ffdKEHq5NFRa1OjAz`, title "Three.js clockwork lighthouse island", **51 LLM calls**.
- **Engine monitor** (engine v0.1.73, three screenshots, aggregate over all sessions since 12:37, 201 requests).
- Generators: `%TEMP%\opencode\lh-tokens-{probe,agg,agg2}.py`.

## 2. Tokens of this task (DB, 51 calls)

| Metric | Value |
|---|---|
| Incoming (fresh, non-cached) | **235 952** |
| Incoming total (input + cache read + write) | 4 014 226 |
| Cache read (prefill reuse) | **3 778 274** |
| Cache write | 0 |
| Prompt re-use | **94.1 %** |
| Outgoing (text) | **30 575** |
| Outgoing (reasoning) | 49 331 |
| Generated total (out + reasoning) | 79 906 |
| Per call (avg) | in 4 627 · cache read 74 084 · out 600 · reasoning 967 |

## 3. Prefill and decode

| Metric | Value |
|---|---|
| Σ latency to first token (created→firstToken) | 985 068 ms = **16.4 min** (19.3 s/call) |
| Σ streaming (firstToken→streamed) | 1 637 867 ms = **27.3 min** (32.1 s/call) |
| Σ post-processing (streamed→completed) | 85 682 ms = 1.4 min |
| Σ model time | ≈ 45.2 min |
| Session wall time | ≈ 114 min |
| **Decode (computed for this session)** | 79 906 tok / 27.3 min = **48.8 t/s** |
| Fresh-token prefill (lower bound) | 235 952 tok / 16.4 min ≈ 240 t/s (latency includes queueing and cache re-read) |

Cross-check: computed 48.8 t/s vs **48.4 t/s** from the monitor — consistent.

## 4. Engine monitor data (screenshots, all sessions since 12:37)

| Parameter | Value |
|---|---|
| Model / engine | qwen4-35b-a3b-omko-iq4-xs-sm61-turbo · v0.1.73 · 256K context |
| Decode run average | **48.4 t/s** (min 26.3 · max 70.9) |
| Prefill run average | **453 t/s** (min 42 · max 593) |
| Per request (avg) | 124 534 in · 1 249.1 out |
| Prompt reused | 98 %; 24 430 629 tokens over all time |
| Last request | 102 518 of 102 522 prompt tokens reused |
| Context fill | 39 % (103K/256K): Cached 103k · Reading 0 · Answer 0 · Free 160k |
| VRAM | 6.9 / 8 GB · experts 1 223 (1.9 GB) |
| System RAM | 26.2 / 32 GB |
| GPU | 48 °C · power avg 114 W of 250 W · PCIe Gen3 x16 (0.1 MB/s) · load 0 % (idle) |
| Conversation cache | parked/restored 3/3 · parked memory 0.3 / 0.5 GB |
| Requests | 201 since 12:37 |

## 5. Caveats

- The monitor aggregates **all** sessions since 12:37 (including this one); the DB figures are strictly this task.
- `tokens_input` in `session_v2` at the first measurement was 232 107 — it grew while the report was being written; the §2 table has re-computations from per-message usage at snapshot time (51 calls).
- Cache write 0: prefixes were re-read from parked states, writes were not recorded by the engine.
