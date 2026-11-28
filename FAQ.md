### Will splitting a model make it faster?

**No, not for one request.** Pipeline parallelism adds *capacity*: it lets you run a model that doesn't fit on any one machine. One request keeps one stage busy at a time, and every stage boundary adds a network round trip, so a single stream is slower than the same model on one machine that can hold it. Throughput gains need several requests in flight, which arrives with micro-batching ([#23](https://github.com/visheshrwl/shardline/issues/23)).

### Why not just use llama.cpp's RPC backend?

It was measured first. Over the same Wi-Fi link, llama.cpp RPC splitting TinyLlama between an M5 and an RTX 3050 decoded **22.1 ± 6.3 tokens/s, slower than either device alone**, because each token costs several network round trips. shardline sends one activation per stage boundary per token. The projection is about 40 tokens/s on that setup, but **it's a projection, not a measurement yet.** The plan has a pivot rule: if shardline turns out ≥ 20% slower than llama.cpp RPC on the same setup, it becomes a control plane over RPC instead. Details are in [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md).

### Why its own engine, rather than a patched llama.cpp, MLX or ONNX Runtime?

The stage engine is a few hundred lines on ggml's public API, so it gets ggml's CPU, Metal and CUDA kernels without maintaining a fork of llama.cpp's fast-moving internals. MLX had no decode advantage at this size and would add a second weight format. ONNX Runtime's CoreML provider failed to build the model. The reasoning and numbers are in [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md#backend).

### Which models can I run?

GGUF files with the `llama` architecture and no RoPE scaling: TinyLlama (tested), Llama 2 and Llama 3.0 (should work, not yet compared). Llama 3.1+ and other architectures are refused at load. Quantized files are untested. See [Which models work](https://github.com/visheshrwl/shardline#which-models-work).

### Does it give the same answers as running the model normally?

On one backend, **every split is bit-exact** with a single worker. CI checks this on every change, on the CPU. Against Hugging Face's fp32 model, greedy tokens are equal on TinyLlama, within 1.3e-4 in the logits on the CPU. Across *different* backends (Metal → CPU, CUDA → CPU), results agree closely but not bit for bit, because each backend rounds differently.

### Which platforms are supported?

macOS on Apple Silicon (CPU and Metal) and Linux x86-64 (CPU, plus NVIDIA device reporting). No Windows, and release builds for macOS are Apple Silicon only.

### Can I use my NVIDIA GPU?

The `cuda` preset reports the GPU's memory today. Running layers on it via `-DSHARDLINE_GGML_CUDA=ON` uses ggml's CUDA kernels, the same ones the spike measured, but it isn't covered by CI yet. Reports are welcome on [[Hardware Reports]].

### Is it safe to run on my network?

Not on an untrusted one. The worker has **no authentication or encryption** yet, and anyone who can reach its port can load and run models from its model directory. It listens on `127.0.0.1` by default. mTLS cluster join is on the roadmap. See [`SECURITY.md`](https://github.com/visheshrwl/shardline/blob/main/SECURITY.md).

### When will there be an OpenAI-compatible API, text prompts and automatic splitting?

They're the next steps on the [roadmap](https://github.com/visheshrwl/shardline#roadmap): text prompts ([#18](https://github.com/visheshrwl/shardline/issues/18)), `shardline serve` ([#20](https://github.com/visheshrwl/shardline/issues/20)) and the planner ([#15](https://github.com/visheshrwl/shardline/issues/15)). There are no dates. Contributions speed them up.

### How can I help?

Run it on your hardware and add a [[Hardware Report|Hardware Reports]], answer questions in [Discussions](https://github.com/visheshrwl/shardline/discussions), or pick up a [`good first issue`](https://github.com/visheshrwl/shardline/labels/good%20first%20issue). Start with [`CONTRIBUTING.md`](https://github.com/visheshrwl/shardline/blob/main/CONTRIBUTING.md).
