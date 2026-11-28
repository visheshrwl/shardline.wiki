How to split one model across several machines, for example a Mac and a Linux box. Do [[Getting Started]] on one machine first.

> ⚠️ **The worker's port has no authentication or encryption yet.** Anyone who can reach it can load and run models from its model directory. Only listen beyond loopback on a network you trust. mTLS is on the [roadmap](https://github.com/visheshrwl/shardline#roadmap).

> Speed across two machines hasn't been measured yet. What exists is a projection in [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md). If you run this, your numbers are very welcome on [[Hardware Reports]].

## The shape of it

```
           coordinator (shardline generate)
           │        ▲              │        ▲
    tokens │        │ hidden state │        │ next token
           ▼        │              ▼        │
        worker A (layers 0..k)   worker B (layers k..n, head)
```

The coordinator relays every hop: it sends tokens to the first worker, passes its hidden states to the next, and gets the next token back from the last. Workers don't talk to each other. The coordinator can run on any machine, including one of the workers.

## 1. On every worker machine

Install or build the worker. On Linux also install `avahi-daemon` and the runtime libraries listed in the [README](https://github.com/visheshrwl/shardline#install-a-release).

**Put the model on every machine.** Weights aren't delivered over the network yet ([#29](https://github.com/visheshrwl/shardline/issues/29)), so each worker reads the whole file from its own disk, even though it only loads its own layers:

```bash
shardline model add tinyllama-f16.gguf     # same file on every machine → same digest
```

Without the Python package on that machine, copy the file to `~/.cache/shardline/models/<sha256>.gguf` yourself (`shasum -a 256` on macOS, `sha256sum` on Linux).

Then start the worker on a reachable address and announce it:

```bash
shardline-worker --listen 0.0.0.0:50051 --advertise
```

- **macOS:** the application firewall asks whether `shardline-worker` may accept incoming connections. Allow it.
- **Linux:** open the port if you run a firewall (`sudo ufw allow 50051/tcp`), and make sure `avahi-daemon` is running, or `--advertise` exits with an error.

## 2. Find the workers

From the machine that will coordinate:

```bash
shardline discover
```

It lists each worker announced over mDNS, with the first address that answers from this machine. mDNS doesn't cross subnets or most VPNs. Over Tailscale or between subnets, skip discovery and use the addresses directly.

Check each one:

```bash
shardline stats mac.local:50051
shardline stats 192.168.1.20:50051
```

## 3. Choose the split

Until the planner exists ([#15](https://github.com/visheshrwl/shardline/issues/15), [#16](https://github.com/visheshrwl/shardline/issues/16)) you choose the cuts. Rules of thumb:

- Give each machine layers in proportion to the memory `stats` reports as usable. That's not total RAM: on a Mac, the GPU's working-set limit is capped by the RAM that's actually free.
- The **first** stage also holds the token embedding, and the **last** holds the output head. With a large vocabulary these are big, so give those stages slightly fewer layers.
- Fewer stages means fewer network hops per token. Use the smallest number of machines the model fits on.

## 4. Generate

```bash
shardline generate --model <sha256> \
  --stage mac.local:50051 --stage 192.168.1.20:50051 --cuts 11 \
  --tokens 1,15043,3186 --max-new-tokens 32
```

`--stage` order is pipeline order. Three machines take two cuts, for example `--cuts 8,16`.

## Backends per machine

| Machine | Build | Layers run on |
|---|---|---|
| Apple Silicon Mac | `--preset metal` | Apple GPU |
| Linux, any | `--preset cpu` | CPU |
| Linux, NVIDIA | `--preset cuda` | CPU. The preset only *reports* the GPU. `-DSHARDLINE_GGML_CUDA=ON` lets ggml run layers on it, but CI doesn't cover that path yet |

Splits across different backends match Hugging Face closely but not bit for bit. That's expected; see the tolerances in [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md#proposed-parity-tolerances).
