# Building Agents in Python

## Prerequisites
- Python basics (async, APIs, virtualenv)
- Familiarity with [[Large Language Models]]
- Some experience with [[RAG]]

## Steps
1. Choose [[LLM Backends]] (ex: [[vLLM]] or llama.cpp)
2. Add knowledge via [[RAG]]
3. Connect actions via [[MCP]] or direct [[Tools & APIs]]
4. Add [[Memory]] to keep context
5. Wrap into an [[Agent]] framework (LangChain, CrewAI, LlamaIndex)

## Example Stack
- vLLM → serving the model
- FAISS → vector DB for retrieval
- LangChain → orchestration
- MCP → standardized tool connection
