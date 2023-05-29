Welcome to the Akcio wiki!

## About Akcio

With Akcio, you are able to build a knowledge-enhanced ChatBot using LLM service like ChatGPT.
The system is built on top of Langchain Agent using vector database for semantic search and memory storage for context support. You can find more about the workflow and related sources through documents:

  - [Architecture](./About/Architecture.md)
  - [Modules](./About/Modules.md)
  - [Demo](./About/Demo.md)
  - [Resources](./About/Resources.md)


## General Use

For ease of use, Akcio builds system with default modules and starts service using FastAPI. You can follow tutorials below to have a quick start:

  - Get Started
    - [Prerequisites](./Use/Prerequisites.md)
    - [Deployment](./Use/Deployment.md)
    - [Configuration](./Use/Configuration.md)
  - User Guide
    - [Online Operations](./Use/Online_Operations.md)
    - [Offline Tools](./Use/Offline_Tools.md)
    - [Chat Features](./Use/Chat_Features.d)

## Customization

Akcio has its modules independent, which enables the flexibility of module customization. With documents below, you are able to build your own chatbot with modules customized before starting service.

  - [Agent: ChatAgent](./Develop/ChatAgent.md)
  - [LLM: ChatAI](./Develop/ChatAI.md)
  - [Embedding: TextEncoder](./Develop/TextEncoder.md)
  - [Store: VectorStore](./Develop/VectorStore.md)
  - [Store: ScalarStore](./Develop/ScalarStore.md)
  - [Store: MemoryStore](./Develop/MemoryStore.md)
  - [DataLoader: DataParser](./Develop/DataParser.md)
  - [DataLoader: Question Generator](./Develop/QuestionGenerator.md)