# vLLM

- High-performance inference engine for LLMs
- Designed for **serving many requests** efficiently
- Supports continuous batching → multiple prompts at once
- Great for [[Agents]] and RAG pipelines

**Related:** [[LLM Backends]], [[RAG]], [[MCP]]

High-performance inference engine for LLMs.

## Install
```bash
pip install vllm
```

```
from vllm import LLM, SamplingParams

llm = LLM(model="facebook/opt-125m")
params = SamplingParams(temperature=0.7, top_p=0.95, max_tokens=128)

outputs = llm.generate(["Hello, I'm learning agents!"], params)
for o in outputs:
    print(o.outputs[0].text)

```

