**Activation / hidden state**: the vector per token that one stage hands to the next. It's what crosses the network between workers, as float32 today.

**Backend**: what a worker's layers run on: ggml's CPU, Metal (Apple GPU) or CUDA (NVIDIA) kernels.

**Coordinator**: the Python side (`shardline generate`, and later `shardline serve`). It loads shards on the workers and relays every hop: tokens to the first stage, hidden states between stages, and the next token back from the last.

**Cut**: a layer index where the next stage starts. Two stages need one cut (`--cuts 11` → layers 0–10 and 11–21). Three stages need two.

**Decode**: generating one token at a time after the prompt. It's limited by memory bandwidth, and it's where network latency per token hurts most.

**Digest**: a model's SHA-256. Workers find models as `<digest>.gguf` in their `--model-dir`. A request can name a digest but never a path.

**GGUF**: the model file format from llama.cpp and ggml. One file serves every backend.

**Head**: the final norm and output projection that turn the last hidden state into logits. It lives on the last stage.

**Hop**: one round trip between the coordinator and one worker. A token costs one hop per stage.

**Micro-batching**: keeping several requests in flight, so that while one stage works on request A, another works on request B. That's how a pipeline turns capacity into throughput ([#23](https://github.com/visheshrwl/shardline/issues/23)).

**Oracle**: the reference that output is checked against. That's Hugging Face transformers in fp32 on the CPU (`scripts/reference.py`, `scripts/compare.py`).

**Pipeline parallelism**: splitting a model by layers, so each machine runs a contiguous range in turn. Contrast with tensor parallelism, which splits every layer across devices and needs a much faster link.

**Planner**: the future component that picks the cuts from each worker's measured speed and usable memory ([#15](https://github.com/visheshrwl/shardline/issues/15)). You choose `--cuts` by hand until then.

**Prefill**: processing the whole prompt in one forward pass before decoding starts.

**RoPE / RoPE scaling**: rotary position embeddings. Llama 3.1+ rescales their frequencies (`rope_freqs.weight`). shardline doesn't implement that yet, so it refuses those files rather than run them wrong.

**Session**: one generation's KV cache on a worker. It belongs to the gRPC stream that started it and is freed when that stream ends.

**Shard**: the layer range, plus embedding or head where relevant, that one worker has loaded. A worker holds one shard at a time.

**Stage**: one worker's place in the pipeline, given by one `--stage HOST:PORT`.

**Usable memory**: what a worker can actually allocate for weights. That's not total RAM. On a Mac, it's the Metal working-set limit capped by the RAM that's actually free. `shardline stats` reports it.

**Worker**: the C++ process (`shardline-worker`) that serves `shardline.v1.WorkerService` over gRPC and runs one shard.
