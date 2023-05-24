- [Build a Demo](#build-a-demo)
- [Play it Online](#play-it-online)

## Build a Demo

Before getting started, you need to have database services ready to connect.
For example, if you're using default modules, you should prepare:
- vector store: [Milvus](https://milvus.io/docs) or [Zilliz Cloud](https://zilliz.com/doc/quick_start)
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

3. Configuration (Optional)

Modify `store/config.py` to change connection addresses:

```python
# Vector db configs
vectordb_config = {
   'host': 'localhost',
   'port': 19530,
   'top_k': 10,
}

# Memory db configs
memorydb_config = {
   'connect_str': 'postgresql://postgres:postgres@localhost/chat_history'
}
```

4. Start Gradio

```python
python gradio_demo.py
```

<img src='https://github.com/zilliztech/akcio/blob/master/pics/gradio_run.png' width='60%' alignment='centre'>

5. Open in browser

Open local or public url returned by step 4 to access the online demo.

<img src='https://github.com/zilliztech/akcio/blob/master/pics/gradio_ui.png' width='60%' alignment='centre'>

## Play it Online

- Load data
- Start conversation