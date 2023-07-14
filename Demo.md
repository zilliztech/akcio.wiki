- [Build a Demo](#build-a-demo)
- [Play it Online](#play-it-online)

## Build a Demo

Before getting started, you need to have llm and database services ready to connect.
For example, if you're using **default** modules, you should prepare:
- llm: [OpenAI API Key](https://platform.openai.com/account/api-keys)
- vector store: [Milvus](https://milvus.io/docs) or [Zilliz Cloud](https://zilliz.com/doc/quick_start)

Follow steps below to build a demo with Gradio interface:

1. Downloads

```shell
$ git clone https://github.com/zilliztech/akcio.git
$ cd akcio
```

2. Installation

```shell
$ pip install -r requirements.txt
```

3. Configuration

For example:

```shell
$ export OPENAI_API_KEY=your_keys_here  # Make sure your API key has access/credits for the selected service (default: gpt-3.5-turbo)
$ export MILVUS_URI=https://localhost:19530  # This will connect to a local-hosted Milvus with port 19530
$ export SQL_URI=sqlite:///./sqlite.db  # This will use SQLite with storage at ./sqlite.db
```

Refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration) for more detailed instructions.


4. Start Gradio

```shell
python gradio_demo.py --towhee
# python gradio_demo.py --langchain
```

<p align='center'>
   <img src='https://github.com/zilliztech/akcio/blob/main/pics/gradio_run.png' width='60%'>
</p>


5. Open in browser

Open local or public url returned by step 4 to access the online demo.

## Play it Online

- Load data

<p align='center' width='60%'>
   <img src='https://github.com/zilliztech/akcio/blob/main/pics/gradio_insert.png'>
</p>

- Start conversation

<p align='center' width='60%'>
   <img src='https://github.com/zilliztech/akcio/blob/main/pics/gradio_query.gif'>
</p>