# Prompt Engineering

- Crafting effective instructions for LLMs
- Techniques:
  - Few-shot prompting
  - Chain of Thought
  - Role prompting

**Related:** [[Agents]], [[Large Language Models]]

## Example: Structured JSON Output
```python
query = "Summarize benefits of RAG."

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Answer in JSON."},
        {"role": "user", "content": query}
    ]
)
print(resp.choices[0].message.content)
```
