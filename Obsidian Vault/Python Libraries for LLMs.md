---
id: llm-libraries-python
title: Python Libraries for LLMs
tags: [llm, python, libraries, openai, anthropic, huggingface, llama-cpp]
---

# Python Libraries for LLMs

## OpenAI API
```python
from openai import OpenAI

client = OpenAI(api_key="YOUR_KEY")
resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain RAG in one sentence."}
    ]
)
print(resp.choices[0].message.content)
```

## Anthropic (Claude)
```python
from anthropic import Anthropic

client = Anthropic(api_key="YOUR_KEY")
msg = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=300,
    messages=[
        {"role": "user", "content": "Summarize MCP in simple words."}
    ]
)
print(msg.content[0].text)
```

## Hugging Face Transformers
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

model = AutoModelForCausalLM.from_pretrained("tinyllama/tinyllama-1.1b", device_map="auto")
tokenizer = AutoTokenizer.from_pretrained("tinyllama/tinyllama-1.1b")

inputs = tokenizer("Hello from TinyLlama!", return_tensors="pt").to(model.device)
outputs = model.generate(**inputs, max_new_tokens=50)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

## Llama.cpp (local GGUF models)
```python
from llama_cpp import Llama

llm = Llama(model_path="./models/tinyllama.gguf")
output = llm("Tell me a fun fact about Python.", max_tokens=64)
print(output["choices"][0]["text"])
```