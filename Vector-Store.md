The VectorStore module is used to store doc embeddings and enable semantic search. By default, it uses `Milvus` in LangChain.

If you want to configure this module in operations, refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#store).

If you want to use your own method, follow steps below:

1. Write your module and add the script file under the vector_store directory.
    Your module should follow API design below to adapt operations in chatbot:

    **`VectorStore(table_name: str, embedding_func: Embeddings)`**

    **Parameters:**

    - `table_name (str)`: table name in vector database
    - `embedding_func (Embeddings)`: embedding method to convert query or documents to vectors

    **Methods:**

    - `insert`: data insert, given a list of documents, returns how many data entities inserted
    - `search`: semantic search, given a query in string, returns a list of useful documents

2. You need to import MemoryStore from your module file instead of default file. Just modify [__init__.py](https://github.com/zilliztech/akcio/blob/master/src/store/__init__.py) under the store directory.

    ```python
    from .vector_store.your_file import VectorStore
    ```

