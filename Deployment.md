With all [prerequisites](https://github.com/zilliztech/akcio/wiki/Prerequisites) are met,
you are ready to deploy the Akcio system.

1. Set up connections

    The commands below set up default modules with your accounts.
    To configure more arguments, refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration).

    ```shell
    # Set up LLM (eg. OpenAI)
    $ export OPENAI_API_KEY=your_keys_here

    # Set up Vector Store (eg. Milvus)
    $ export MILVUS_HOST=localhost
    $ export MILVUS_PORT=19530

    # Set up Scalar Store (eg. Elastic)
    $ export ES_HOSTS=https://localhost:9200
    $ export ES_CA_CERTS=path/to/es_ca_certs
    $ export ES_USER=elastic
    $ export ES_PASSWORD=your_es_password

    # Set up Memory Store (eg. Postgresql)
    $ export PG_URI=postgresql://postgres:postgres@localhost/chat_history
    ```

2. Start service using FastAPI

    The Akcio source code provides a script to run a FastAPI service with default address `localhost:8900`.

    ```shell
    $ python main.py
    ```

3. Check APIs via browser

    Visit https://localhost:8900/docs in browser to access the web service.

    <p align='center'>
        <img src='https://github.com/zilliztech/akcio/blob/master/pics/fastapi.png' width='75%'>
    </p>

    > `/`: Check service status
    >
    > `/answer`: Generate answer for the given question, with assigned session_id and project
    >
    > `/project/add`: Add data to project (will create the project if not exist)
    >
    > `/project/drop`: Drop project including delete data in both vector and memory storages.

    For more details about how to use these APIs, refer to [Online Operations](https://github.com/zilliztech/akcio/wiki/Online-Operations).