With all [prerequisites](https://github.com/zilliztech/akcio/wiki/Prerequisites) are met,
you are ready to deploy the Akcio system.

## Configure

You can configure all arguments by modifying [config.py](./config.py) to set up your system with default modules.

The commands below simply set up default modules with your environment.
To configure more arguments, refer to [Configuration Guide](https://github.com/zilliztech/akcio/wiki/Configuration).

- Set up LLM (eg. OpenAI)
    ```shell
    $ export OPENAI_API_KEY=your_keys_here
    ```

    <details>

    <summary> Check how to <strong>SWITCH LLM</strong>. </summary>
        If you want to use another supported LLM service, you can change the LLM option and set up for it.
        Besides directly modifying the configuration file, you can also set up via environment variables.
        For example, to use Ernie instead of OpenAI, you need to change the option and set up Ernie API key & secret key:

    ```shell
    $ export LLM_OPTION=ernie
    $ export ERNIE_API_KEY=your_ernie_api_key
    $ export ERNIE_SECRET_KEY=your_ernie_secret_key
    ```
    </details>

- Set up Vector Store (eg. Milvus or Zilliz Cloud)
    ```shell
    $ export MILVUS_URI=https://localhost:19530
    ```

- (Optional) Set up Scalar Store (eg. Elastic)
    > To enable scalar store, set `USE_SCALAR=True` in [store configuration](https://github.com/zilliztech/akcio/blob/main/src_langchain/store/config.py) under store directory.
    ```shell
    $ export ES_HOSTS=https://localhost:9200
    $ export ES_CA_CERTS=path/to/es_ca_certs
    $ export ES_USER=elastic
    $ export ES_PASSWORD=your_es_password
    ```

- Set up Memory Store (eg. Postgresql)
    ```shell
    $ export SQL_URI=postgresql://postgres:postgres@localhost/chat_history
    ```

    Make sure you have the database service ready with the proper uri.
    Please note that LangChain mode only supports Postgresql for now.

## Run

### Option 1: FastAPI

The Akcio source code provides a script to run a FastAPI service with the default address `localhost:8900`.

**1. Start with Towhee or LangChain:**

```shell
$ python main.py --towhee
# $ python main.py --langchain
```

**2. Visit via browser:**

Visit https://localhost:8900/docs in browser to access the web service.

<p align='center'>
    <img src='https://github.com/zilliztech/akcio/blob/main/pics/fastapi.png' width='75%'>
</p>

> `/`: Check service status
>
> `/answer`: Generate answer for the given question, with assigned session_id and project
>
> `/project/add`: Add data to project (will create the project if not exist)
>
> `/project/drop`: Drop project including delete data in both vector and memory storages.

For more details about how to use these APIs, refer to [Online Operations](https://github.com/zilliztech/akcio/wiki/Online-Operations).



### Option 2: Gradio

You can also start a service with simple user interface powered by Gradio:

**1. Start with Towhee or LangChain:**

```shell
$ python start_gradio.py --towhee
# $ python start_gradio.py --langchain
```

**2. Visit via browser:**

Visit https://localhost:8900 (you can find your url from the output of step 1) in browser to access the demo.

For more details about Gradio demo, refer to [Demo](https://github.com/zilliztech/akcio/wiki/Demo).