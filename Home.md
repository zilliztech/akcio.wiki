Welcome to the Akcio wiki!

[Akcio](https://github.com/zilliztech/akcio) is published under the [Server Side Public License (SSPL) v1](https://github.com/zilliztech/akcio/blob/main/LICENSE).

## About Akcio

With Akcio, you are able to build a knowledge-enhanced ChatBot using LLM service like ChatGPT.
You will learn how to start a backend service using FastAPI, which provides standby APIs to support further applications.
Alternatively, we show how to use Gradio to build an online demo with user interface.
You can find more about the workflow and related sources through documents:

  - [Architecture](https://github.com/zilliztech/akcio/wiki/Architecture)
  - [Modules](https://github.com/zilliztech/akcio/wiki/Modules)
  - [Demo](https://github.com/zilliztech/akcio/wiki/Demo)
  - [Resources](https://github.com/zilliztech/akcio/wiki/Resources)

Our team leverages this technology to bring forth an online product: **[OSSChat](osschat.io)**.

## General Use

For ease of use, Akcio builds system with default modules and starts service using FastAPI. You can follow tutorials below to have a quick start:

  - Get Started
    - [Prerequisites](https://github.com/zilliztech/akcio/wiki/Prerequisites)
    - [Deployment](https://github.com/zilliztech/akcio/wiki/Deployment)
    - [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration)
  - User Guide
    - [Online Operations](https://github.com/zilliztech/akcio/wiki/Online-Operations)
    - [Offline Tools](https://github.com/zilliztech/akcio/wiki/Offline-Tools)


## Customization

Akcio offers two AI platforms to choose from: [Towhee](https://github.com/towhee-io/towhee) or [LangChain](https://github.com/hwchase17/langchain). Both modes allow customization by modifying submodules.

- Towhee:

  In Towhee mode, the source code includes two main parts: pipelines & memory.
  You can check the following documents to learn how to customize each part:

  - [Pipelines](https://github.com/zilliztech/akcio/wiki/Towhee-Pipelines)
  - [Memory](https://github.com/zilliztech/akcio/wiki/Towhee-Memory)

- LangChain:

  In LangChain mode, Akcio has its modules independent, which enables the flexibility of module customization. With documents below, you are able to build your own chatbot with modules customized before starting service.

  - [Agent: ChatAgent](https://github.com/zilliztech/akcio/wiki/LangChain-Agent)
  - [LLM: ChatLLM](https://github.com/zilliztech/akcio/wiki/LangChain-LLM)
  - [Embedding: TextEncoder](https://github.com/zilliztech/akcio/wiki/LangChain-Embedding)
  - [Store: VectorStore, ScalarStore, MemoryStore](https://github.com/zilliztech/akcio/wiki/LangChain-Store)
  - [DataLoader: DataParser](https://github.com/zilliztech/akcio/wiki/LangChain-DataLoader)


## Contributing

We welcome contributions from the community to help improve and grow Akcio!

For instructions on how to contribute, please refer to our [contribution guide](https://github.com/zilliztech/akcio/wiki/Contributing)
