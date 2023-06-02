- [Build a Demo](#build-a-demo)
- [Play it Online](#play-it-online)

## Build a Demo

Before getting started, you need to have database services ready to connect.
For example, if you're using default modules, you should prepare:
- vector store: [Milvus](https://milvus.io/docs) or [Zilliz Cloud](https://zilliz.com/doc/quick_start)
- scalar store: [Elastic](https://https://www.elastic.co/)
- memory store: [Postgresql](https://www.postgresqltutorial.com)

Follow steps below to build a Gradio demo:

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

Refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration).

4. Start Gradio

```python
python gradio_demo.py
```

<p align='center'>
   <img src='https://github.com/zilliztech/akcio/blob/master/pics/gradio_run.png' width='60%'>
</p>


5. Open in browser

Open local or public url returned by step 4 to access the online demo.

## Play it Online

- Load data

<p align='center'>
   <img src='https://github.com/zilliztech/akcio/blob/master/pics/gradio_insert.png' width='60%'>
</p>

- Start conversation

<p align='center'>
   <img src='https://github.com/zilliztech/akcio/blob/master/pics/gradio_query.png' width='60%'>
</p>