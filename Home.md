Welcome to the **shardline** wiki.

shardline splits one LLM layer by layer across a few machines on your LAN, Apple Silicon Macs and NVIDIA/Linux boxes together, so you can run a model that doesn't fit in any single machine's memory.

> **Pre-alpha.** A model runs split across workers from the command line, and every split matches a single worker bit for bit. Prompts are still token ids, there's no serving API yet, and the worker has no authentication. The [README](https://github.com/visheshrwl/shardline#status) is the source of truth for what works today.

## Start here

| Page | For |
|---|---|
| [[Getting Started]] | Split a model across workers on one machine in ten minutes |
| [[Running Across Machines]] | Your Mac and your Linux box, serving one model together |
| [[Prompts and Tokens]] | Turning text into token ids, and back, until the tokenizer lands |
| [[Troubleshooting]] | Build errors, models that won't load, workers that can't see each other |
| [[FAQ]] | Is it faster? Why not llama.cpp RPC? Which models? |
| [[Hardware Reports]] | Setups people have run, and how to add yours |
| [[Glossary]] | Stage, cut, shard, hop and the rest |

## Where things live

- **Code and canonical docs:** the [repository](https://github.com/visheshrwl/shardline), [`docs/architecture.md`](https://github.com/visheshrwl/shardline/blob/main/docs/architecture.md) for measurements and design decisions.
- **Bugs:** [Issues](https://github.com/visheshrwl/shardline/issues/new/choose), using the bug report form.
- **Questions and ideas:** [Discussions](https://github.com/visheshrwl/shardline/discussions).
- **Contributing:** [`CONTRIBUTING.md`](https://github.com/visheshrwl/shardline/blob/main/CONTRIBUTING.md).
- **Security problems:** privately, as described in [`SECURITY.md`](https://github.com/visheshrwl/shardline/blob/main/SECURITY.md).

When the wiki and the repository disagree, the repository wins. Please fix the wiki page, or say so in Discussions.
