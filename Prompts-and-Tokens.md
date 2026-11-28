shardline doesn't have a tokenizer yet ([#18](https://github.com/visheshrwl/shardline/issues/18)). `shardline generate` takes the prompt as comma-separated token ids and prints the generated ids. Until #18 lands, use the model's Hugging Face tokenizer on either side.

This needs `transformers`, which comes with the `oracle` extra. In a source checkout:

```bash
uv sync --extra oracle
```

## Text → token ids

For a chat model, apply its chat template, or the model won't answer the way you expect:

```bash
uv run python -c "
from transformers import AutoTokenizer
t = AutoTokenizer.from_pretrained('TinyLlama/TinyLlama-1.1B-Chat-v1.0')
text = t.apply_chat_template([{'role': 'user', 'content': 'Why is the sky blue?'}],
                             add_generation_prompt=True, tokenize=False)
print(','.join(map(str, t.encode(text, add_special_tokens=False))))
"
```

The template already includes `<s>`, so `add_special_tokens=False` stops it being added twice.

For plain text without a template, `t.encode('Hello world')` gives `1,15043,3186`, which is the example in the README.

## Token ids → text

```bash
uv run python -c "
from transformers import AutoTokenizer
t = AutoTokenizer.from_pretrained('TinyLlama/TinyLlama-1.1B-Chat-v1.0')
print(t.decode([450, 14744, 338], skip_special_tokens=True))
"
# The sky is
```

## Text in, text out

Save this as `tok.py`:

```python
"""Encode a chat prompt to token ids, or decode ids from stdin, for TinyLlama."""

import sys

from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("TinyLlama/TinyLlama-1.1B-Chat-v1.0")
if sys.argv[1] == "encode":
    messages = [{"role": "user", "content": sys.argv[2]}]
    text = tokenizer.apply_chat_template(messages, add_generation_prompt=True, tokenize=False)
    print(",".join(map(str, tokenizer.encode(text, add_special_tokens=False))))
else:
    ids = [int(x) for x in sys.stdin.read().strip().split(",")]
    print(tokenizer.decode(ids, skip_special_tokens=True))
```

Then:

```bash
uv run shardline generate --model $DIGEST --stage 127.0.0.1:50051 --stage 127.0.0.1:50052 --cuts 11 \
  --tokens "$(uv run python tok.py encode 'Why is the sky blue?')" --max-new-tokens 64 \
  | uv run python tok.py decode
```

`generate` prints only the generated ids on stdout; which layers each stage loaded goes to stderr, so the pipe sees just the ids.

Use the tokenizer that matches your GGUF. The ids above are only right for TinyLlama and other Llama 2 vocabularies.
