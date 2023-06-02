The ScalarStore is storage of scalar data, which allows information retrieval other than semantic search, such as keyword match.
By default, it uses `ElasticSearch BM25` in LangChain.

If you want to configure this module in operations, refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#store).

If you want to use your own method, follow steps below:

1. Write your module and add the script file under the scalar_store directory.
    Your module should follow API design below to adapt operations in chatbot:

    **`ScalarStore(index_name: str, client: CLIENT)`**

    **Parameters:**

    - `index_name (str)`: table name in scalar database
    - `client`: method to connect database

    **Methods:**

    - `insert`: data insert, given a list of documents, returns how many data entities inserted
    - `search`: scalar search, given a query in string, returns a list of useful documents

2. You need to import MemoryStore from your module file instead of default file. Just modify [__init__.py](https://github.com/zilliztech/akcio/blob/master/src/store/__init__.py) under the store directory.

    ```python
    from .scalar_store.your_file import ScalarStore
    ```
