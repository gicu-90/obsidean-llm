---
id: langchain
title: LangChain
tags: [llm, langchain, chains, agents, rag, memory, python]
---

# LangChain

> [!summary]
> **LangChain** = framework for building apps with LLMs using **chains, agents, memory, and tools**.

## Install
```bash
pip install langchain openai faiss-cpu
```


## Simple Chain

```python
from langchain.chat_models import ChatOpenAI 
from langchain.chains import LLMChain 
from langchain.prompts import PromptTemplate  
llm = ChatOpenAI(model="gpt-4o-mini")  
prompt = PromptTemplate.from_template("Translate this to French: {text}") 
chain = LLMChain(llm=llm, prompt=prompt)  
print(chain.run("Good morning"))
```
## RAG (links to [[RAG]])
```python
from langchain.chains import RetrievalQA
from langchain.vectorstores import FAISS
from langchain.embeddings.openai import OpenAIEmbeddings
from langchain.chat_models import ChatOpenAI

embeddings = OpenAIEmbeddings()
vectorstore = FAISS.from_texts(
    ["Python is great for AI", "LangChain helps with RAG"], embeddings
)

qa = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(model="gpt-4o-mini"),
    retriever=vectorstore.as_retriever()
)

print(qa.run("What helps with RAG?"))

```
