Akcio consists of five essential modules: Agent, LLM, Embedding, Store, and DataLoader.
Each of these modules and its associated concepts are detailed on this page.
Additionally, helpful resources for getting hands-on experience with these modules can be found here.

## Agent

An agent utilizes llm to determine actions and procedures, assembling modules together to create a workflow for a specific task.
The workflow steps are defined through prompt templates, which accept tools and inputs as variables and return formatted outputs.

The default module ChatAgent is built on top of [LangChain Conversation Agent](https://python.langchain.com/en/latest/modules/agents/agents/examples/chat_conversation_agent.html).
It can construct a chat system with action options from given tools like document retrieval.
It is also equipped with llm and memory modules to provide greater flexibility.

Here are some useful links:

- [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#agent): configure prompt templates used in Agent
- [Customization](https://github.com/zilliztech/akcio/wiki/Chat-Agent): write your own Agent module

## LLM

The LLM module is responsible for generating response based on the user's query and the context retrieved from stores.
Besides providing AI response for users, it can also help to analyze the underlying user needs based on context or assume potential user questions given document.

The chatbot normally uses ChatLLM as the default LLM module to generate responses as the final answer, which will be returned to the user end.
In order to adapt the LangChain agent, this must be a [LangChain BaseChatModel](https://github.com/hwchase17/langchain/blob/master/langchain/chat_models/base.py).

By default, it uses ChatOpenAI from LangChain, which calls the chat service of OpenAI. Refer to [LangChain Models](https://python.langchain.com/en/latest/modules/models.html) for more LLM options.

Supported methods:

- [OpenAI Chat](https://github.com/zilliztech/akcio/blob/master/src/llm/openai_chat.py)
- [HuggingFace Dolly](https://github.com/zilliztech/akcio/blob/master/src/llm/dolly_chat.py)
- More models or services (todo) 

Here are some useful links:

- [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#llm): configure LLM module such as switching model, modifying temperature, etc.
- [Customization](https://github.com/zilliztech/akcio/wiki/Chat-LLM): write your own LLM module

## Embedding

The Embedding module provides methods to convert unstructured data to embeddings, which will be stored in VectorStore.
In order to adapt LangChain agent and the vector store, this module must follow [LangChain Embeddings](https://python.langchain.com/en/latest/modules/models/text_embedding.html).

The default module TextEncoder is implemented in VectorStore as a built-in embedding method.

Supported methods:

- [OpenAI Embedding](https://github.com/zilliztech/akcio/blob/master/src/embedding/openai_embedding.py)
- [HuggingFace Hub](https://github.com/zilliztech/akcio/blob/master/src/embedding/langchain_huggingface.py)

Here are some useful links:

- [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#embedding): configure Embedding module such as switching model, disabling normalization.
- [Customization](https://github.com/zilliztech/akcio/wiki/Text-Encoder): write your own Embedding module.

## Store

Store archives data in database and enables information retrieval. There are 3 stores in the Akcio system: vector store, scalar store, and memory store.

Visit [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#store) to learn about how to configure each store such as switching model, disabling normalization, setting up connections.


**VectorStore**

The VectorStore is also responsible for embedding storage and semantic search in the workflow.
It accepts either text or embedding inputs.
For text inputs, it uses a predefined embedding method to convert inputs into embeddings.

Supported methods:
- [Milvus/Zilliz Cloud](https://github.com/zilliztech/akcio/blob/master/src/store/vector_store/milvus.py)
- Other vector databases (todo)

Here are some useful links:

- [Customization](https://github.com/zilliztech/akcio/wiki/Vector-Store): write your own Embedding module.

**ScalarStore**

The Scalar Store is where the metadata of the documents is stored.
It allows for efficient keyword-based search to provide additional information retrieval.

Supported methods:

- [Elastic](https://github.com/zilliztech/akcio/blob/master/src/store/scalar_store/es.py)
- Other databases (todo)

Here are some useful links:

- [Customization](https://github.com/zilliztech/akcio/wiki/Scalar-Store): write your own ScalarStore module.

**MemoryStore**

The Memory Store is responsible for storing and recalling the chat history.
It stores information such as user queries, chatbot responses, and session details.
With this module, the system is able to support fluent multi-round conversations.

Supported methods:

- [Postgresql](https://github.com/zilliztech/akcio/blob/master/src/store/memory_store/pg.py)
- Other databases (todo)

Here are some useful links:

- [Customization](https://github.com/zilliztech/akcio/wiki/Memory-Store): write your own MemoryStore module.

## DataLoader

The DataLoader prepares data ready to be stored.
For basic usage, it only needs DataParser to load data from source as smaller chunks.
For advanced deployment, the system additionally extracts potential questions for doc chunks using QuestionGenerator.

Visit [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#dataloader) to learn about how to configure this module, such as changing chunk size.

### DataParser

The DataParser parses documents from given data source and split documents into a list of doc chunks.
By default, it allows files or urls as data source, and uses [LangChain RecursiveCharacterTextSplitter](https://python.langchain.com/en/latest/modules/indexes/text_splitters.html) to split documents.

Supported methods:
- LangChain text splitter
- [Customized markdown splitter](https://github.com/zilliztech/akcio/blob/master/src/data_loader/data_splitter.py)
- Other text splitters (todo)

Here are some useful links:

- [Customization](https://github.com/zilliztech/akcio/wiki/Data-Parser): write your own DataParser module, for example, using a different text splitter.

### QuestionGenerator

The QuestionGenerator is used to build advanced knowledge base.
It splits a document as smaller chunks and then uses LLM service, such as ChatGPT, to generate potential questions with answers available in the document.
In this case, the system stores embeddings of extracted questions instead of the original documents.
In the query flow, the system will searches for similar questions from vector store, and then returns the source document of retrieved questions.

Here are some useful links:

- [Customization](https://github.com/zilliztech/akcio/wiki/Question-Generator): write your own QuestionGenerator.
