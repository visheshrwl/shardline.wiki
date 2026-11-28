Common problems and fixes. If yours isn't here, check [Issues](https://github.com/visheshrwl/shardline/issues) and [Discussions](https://github.com/visheshrwl/shardline/discussions), or open a bug report. The form asks for exactly what's needed to reproduce it.

## Building the worker

**`google/protobuf/runtime_version.h: No such file or directory`**
The `protoc` on your `PATH` is newer than the protobuf library CMake found, for example a `protoc` in `~/.local/bin` alongside the distro's `libprotobuf`. Check with `which -a protoc` and point CMake at the matching compiler:

```bash
cmake --preset cpu -DProtobuf_PROTOC_EXECUTABLE=/usr/bin/protoc
```

**The first configure fails while downloading ggml**
The build fetches a 38 MB llama.cpp archive pinned by SHA-256. Offline or behind a proxy, point it at a local checkout of release `b11960`:

```bash
cmake --preset cpu -DFETCHCONTENT_SOURCE_DIR_LLAMA_CPP=/path/to/llama.cpp
```

**Missing gRPC or Avahi headers on Linux**
Install the build packages from the [README](https://github.com/visheshrwl/shardline#linux-ubuntu-2404), including `libavahi-compat-libdnssd-dev`.

## Installing a release

**macOS says the worker "cannot be opened" or is damaged**
A tarball downloaded with a browser is quarantined. Run once:

```bash
xattr -dr com.apple.quarantine shardline-worker-<version>-macos-arm64
```

**Linux: `error while loading shared libraries: libgrpc++...`**
The release worker uses the system gRPC:

```bash
sudo apt-get install libgrpc++1.51t64 libprotobuf32t64 libavahi-compat-libdnssd1
```

**Checking a download** — every file has a SHA-256 in `SHA256SUMS`, and build provenance:

```bash
gh attestation verify <file> --repo visheshrwl/shardline
```

## Python

**A test says the protobuf stubs are stale**
The stubs are generated when the package is installed. After a proto change:

```bash
uv sync --reinstall-package shardline
```

## Loading a model

The worker refuses what it can't run correctly, and tells you why:

| Message contains | Meaning | What to do |
|---|---|---|
| `unsupported architecture '…', only llama is supported` | Qwen2, Gemma, Phi, … | Use a `llama`-architecture model. Support is tracked in [#8](https://github.com/visheshrwl/shardline/issues/8) |
| `the model uses RoPE scaling` | Llama 3.1, 3.2 or 3.3 | Not supported yet ([#8](https://github.com/visheshrwl/shardline/issues/8)). Llama 3.0 and Llama 2 don't need it |
| `the model has no tensor …` / `has an unexpected shape` | The file isn't a standard Llama GGUF, or it's damaged | Re-convert it, or check its SHA-256 |
| `cannot read the model file` | No `<sha256>.gguf` in the worker's `--model-dir` | Run `shardline model add` **on that machine**, or check `--model-dir` and `$SHARDLINE_MODEL_DIR` |
| `layers [a, b) are outside the model's N` | A `--cuts` value is past the last layer | Every cut must be between 1 and the number of layers minus 1 |
| `this worker has no … device in ggml` | You asked for `--device metal` or `cuda` on a worker built without it | Rebuild with the `metal` preset (Mac), or use `--device cpu` |

Quantized files (Q8_0, Q4_K_M) may load but haven't been tested. If the output looks wrong, try the F16 file first.

## Workers can't see each other

- **`shardline discover` finds nothing.** mDNS only works on one local network segment: not across subnets, and not over most VPNs, Tailscale included. Pass addresses to `--stage` directly. Also check that the worker was started with `--advertise` on a non-loopback `--listen` address.
- **`--advertise` exits at startup on Linux.** `avahi-daemon` isn't running: `sudo systemctl enable --now avahi-daemon`.
- **`stats` times out from another machine.** The worker is probably listening on `127.0.0.1`, the default. Use `--listen 0.0.0.0:50051`. Then check the firewall: allow the macOS prompt for `shardline-worker`, or `sudo ufw allow 50051/tcp` on Linux. On networks that isolate Wi-Fi clients, wired or Tailscale addresses may be the only path.

## Generation

**`DEADLINE_EXCEEDED` or a hop times out**
The first forward on a backend includes warm-up, and a large prompt on a CPU stage is slow. Raise `--step-timeout` (default 120 s per hop).

**Different tokens on different backends**
CPU, Metal and CUDA round differently, so a split across backends matches Hugging Face closely rather than bit for bit. Splits on **one** backend must match a single worker exactly. If they don't, that's a bug: please report it with the `scripts/compare.py` output.
