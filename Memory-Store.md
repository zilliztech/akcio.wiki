The MemoryStore module records chat history in database.
By default, it uses `PostgresChatMessageHistory` and `ConversationBufferMemory` in LangChain to build memory.

If you want to configure this module in operations, refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration#store).

If you want to use your own method, follow steps below:

1. Write your module and add the script file under the memory_store directory.
    Your module should follow API design below to adapt operations in chatbot:

    **`MemoryStore(table_name: str, session_id: str)`**

    **Parameters:**

    - `table_name (str)`: table name in database
    - `session_id (str)`: identifier for sessions, allowing for different sessions of conversation

    **Attributes:**

    - `memory (BaseMemory)`: a LangChain base memory to adapt agent

    **Methods:**

    - `add_history`: insert chat history to database, given a list of dictionaries with keys of 'question' and 'answer', [{'question': 'xxx', 'answer': 'xxx'}]
    - `get_history`: return chat history in a list of tuples, [('this is question', 'this is answer')]

2. You need to import MemoryStore from your module file instead of default file. Just modify [__init__.py](https://github.com/zilliztech/akcio/blob/master/src/store/__init__.py) under the store directory.

    ```python
    from .memory_store.your_file import MemoryStore
    ```

