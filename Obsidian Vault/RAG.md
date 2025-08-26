# RAG (Retrieval-Augmented Generation)

## Why use RAG?
- LLMs forget facts or hallucinate
- RAG injects external knowledge dynamically

## Steps
1. Create [[Embeddings]] for your documents
2. Store them in a [[Vector Databases]]
3. At query time → retrieve top matches
4. Inject into LLM context

## Tools
- LangChain retrievers
- LlamaIndex
- FAISS / Pinecone / Weaviate

## LangChain + FAISS Example
```python
from langchain.chains import RetrievalQA
from langchain.vectorstores import FAISS
from langchain.embeddings.openai import OpenAIEmbeddings
from langchain.chat_models import ChatOpenAI

# Build embeddings + store
embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_texts(
    ["Python is great for AI", "Obsidian is good for notes"],
    embeddings
)

qa = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4o-mini"),
    retriever=vectorstore.as_retriever()
)

print(qa.run("What tool helps with note taking?"))
```