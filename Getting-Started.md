This walks through splitting a model across two workers on **one machine**. It's the quickest way to see shardline work before involving a network. For two or more machines, continue with [[Running Across Machines]].

## 1. Install

Either download a release (worker for macOS arm64 or Linux x86-64, plus the Python wheel) as shown in the [README](https://github.com/visheshrwl/shardline#install-a-release), or build from source:

```bash
git clone https://github.com/visheshrwl/shardline && cd shardline
uv sync
cd worker && cmake --preset cpu && cmake --build --preset cpu && cd ..
```

On a Mac, use `--preset metal` instead of `cpu` to run layers on the Apple GPU. The [README](https://github.com/visheshrwl/shardline#build) lists the packages to install first (Homebrew on macOS, apt on Ubuntu).

The rest of this page assumes a source build, so the worker is at `worker/build/cpu/shardline-worker`. With a release tarball, use its `bin/shardline-worker` and drop `uv run` from the `shardline` commands.

## 2. Check that it works, no download needed

```bash
scripts/e2e_smoke.sh --backend cpu
```

This builds a random 4-layer Llama, starts real workers, splits it over one, two and three of them, and compares the results with a single worker and with Hugging Face. You should see `8 of 8 checks passed`. If not, see [[Troubleshooting]].

## 3. Get a model

The tested model is **TinyLlama 1.1B Chat v1.0 as an F16 GGUF**. Most GGUF files on the Hub are quantized (untested) or Llama 3.1+ (refused), so convert it yourself. See [Which models work](https://github.com/visheshrwl/shardline#which-models-work) for the steps and for which other models load.

Then add it to the model store. The worker finds models by SHA-256, never by path:

```bash
DIGEST=$(uv run shardline model add tinyllama-f16.gguf)   # copies it to ~/.cache/shardline/models/<sha256>.gguf
echo $DIGEST
```

## 4. Start two workers

```bash
worker/build/cpu/shardline-worker --listen 127.0.0.1:50051 &
worker/build/cpu/shardline-worker --listen 127.0.0.1:50052 &
uv run shardline stats 127.0.0.1:50051
```

`stats` shows the worker's devices and how much memory it can actually use.

## 5. Generate across both

TinyLlama has 22 layers. `--cuts 11` gives layers 0–10 to the first `--stage` and 11–21 to the second:

```bash
uv run shardline generate --model $DIGEST \
  --stage 127.0.0.1:50051 --stage 127.0.0.1:50052 --cuts 11 \
  --tokens 1,15043,3186 --max-new-tokens 16
```

The output is token ids too. `1,15043,3186` is `<s> Hello world`. To use your own text and read the answer, see [[Prompts and Tokens]].

Run it again without `--cuts` and a single `--stage`: on the same backend, the tokens are identical. That bit-exactness is a property shardline guarantees and tests for.

## Next

- [[Running Across Machines]]
- [[Hardware Reports]]: tell us what you ran it on
