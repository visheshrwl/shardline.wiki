Setups shardline has been run on, and what was measured. shardline is built for hardware the maintainer doesn't own, so **your report is one of the most useful contributions there is**, even if all you did was run the smoke test.

## Reports

| Date | Who | Machines | Link | Backend(s) | Model | What ran | Result |
|---|---|---|---|---|---|---|---|
| 2026-11-15 | @visheshrwl | Apple M5, 16 GB, macOS 27.2.1 | (single machine) | Metal, F16 | TinyLlama 1.1B | Decode, one stage (spike) | 57.3 tok/s; llama.cpp 58.4 |
| 2026-11-15 | @visheshrwl | RTX 3050 Laptop 4 GB, Ubuntu 24.04, CUDA 12.8 | (single machine) | CUDA, F16 | TinyLlama 1.1B | Decode, one stage (spike) | 75.5 tok/s; llama.cpp 83.0 |
| 2026-11-15 | @visheshrwl | M5 + RTX 3050 Laptop | Wi-Fi via Tailscale | llama.cpp RPC, for comparison | TinyLlama 1.1B | Decode, split 1:1 | 22.1 ± 6.3 tok/s; TCP RTT p50 9.1 ms (8 KB) |
| 2026-11-15 | @visheshrwl | Apple M5 | loopback | Metal, F16 | TinyLlama 1.1B | `e2e_smoke --model tinyllama`, 1–3 workers | Bit-exact with one worker; matches HF (max Δlogit 4.3e-2) |

Spike rows come from [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md), which has the full method.

**Wanted most:** any split across **two physical machines**, NVIDIA GPUs other than the 3050, M1–M4 Macs, wired Ethernet or Thunderbolt links, and larger models.

## Add yours

Edit this page and add a row, or post the same details in [Discussions](https://github.com/visheshrwl/shardline/discussions) and someone will add it. Include:

- **Machines:** chip or GPU, memory, OS version, and driver/CUDA version
- **Link:** Ethernet (speed), Wi-Fi, Tailscale or Thunderbolt, and the round-trip time if you measured it (`python3 spike/tcp_rtt.py`)
- **Backend and weights:** CPU, Metal or CUDA, and F16, F32 or a quantized type
- **Model**, and the `--cuts` you used
- **What ran:** `scripts/e2e_smoke.sh` (paste its summary) or `shardline generate`, with tokens per second if you timed it
- **Version:** `shardline --version` and `shardline-worker --version`

Negative results count too. "It didn't build on X because Y" saves the next person an evening. If you hit a bug, please also file it as an issue.
