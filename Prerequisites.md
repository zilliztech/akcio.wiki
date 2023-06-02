Before getting started, you need to have Python 3 (3.7-3.9 is recommended) ready and prepared database services in advance.
Here are default services for you to prepare:

- Vector Store: [Milvus](https://milvus.io/docs) or [Zilliz Cloud](https://zilliz.com/doc/quick_start)
- Scalar Store: [Elastic](https://https://www.elastic.co/)
- Memory Store: [Postgresql](https://www.postgresqltutorial.com)

Then you can follow steps below to download source codes and install required dependencies.

1. Downloads

    ```shell
    $ git clone https://github.com/zilliztech/akcio.git
    $ cd akcio
    ```

2. Install dependencies

    ```
    $ pip -r requirements.txt
    ```

    Here are versions verified:
    | package | version |
    | -- | -- |
    | langchain | 0.0.151 |
    | unstructured | 0.7.0 |
    | pdf2image | 1.16.3 |
    | psycopg | 3.1.9 |
    | openai | 0.27.7 |
    | gradio | 3.30.0 |
    | fastapi | 0.95.2 |
    | uvicorn | 0.22.0 |