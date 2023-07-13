You can follow instructions below to configure each default module.
Please note this is only for users to set up the system, which does NOT include any instructions for module customization. To build your own module, you should follow guides for developers.

## Agent

[Optional]:

It is optional to configure agent.
If you want to change prompt template for your scenarios, you can modify prompt template via [prompt.py](https://github.com/zilliztech/akcio/blob/main/src_langchain/agent/prompt.py) under the agent directory:

```python
# Set system prompt
PREFIX = """Your system prompt goes here."""

# Define response format in user message
FORMAT_INSTRUCTIONS = """Your instructions for format response here."""

# Pass tools like search in user message
SUFFIX = """Your method to pass tools like search here."""

# Pass search results in user message
TEMPLATE_TOOL_RESPONSE = """Your method to pass search results and query here."""
```

## LLM

[Mandatory]:

Set up your OpenAI API key.

```shell
$ export OPENAI_API_KEY=your_keys_here
```

[Optional]:

By default, the LLM module calls OpenAI Chat service using GPT-3.5 model with a temperature value of 0.
If you want to change LLM parameters, you can modify [config.py](https://github.com/zilliztech/akcio/blob/main/src_langchain/llm/config.py) under the llm directory.

```python
chatllm_configs = {
    'model_name': 'gpt-3.5-turbo',
    'temperature': 0,
    # 'openai_api_key':'your_openai_key_goes_here',  # will use enviornment variable if not set in configs
    # 'openai_organization': ‘your_organization_goes_here’,  # will use enviornment variable if not set in configs
    # 'request_timeout': 600,  # in seconds
    # 'max_retries': 3,
    # 'streaming': False,
    # 'n': 1,
    # 'max_tokens': 1000
}
```

More options of parameters are available at [OpenAI API Reference](https://platform.openai.com/docs/api-reference/chat).

## Embedding

[Optional]:

By default, the embedding module uses [LangChain SentenceTransformersEmbeddings](https://python.langchain.com/en/latest/modules/models/text_embedding/examples/sentence_transformers.html) to convert text inputs to vectors.

- model: multi-qa-mpnet-base-cos-v1(420MB)
- dim: 768
- normalization: True

If you want to change model or disable normalization, you can modify [config.py](https://github.com/zilliztech/akcio/blob/main/src_langchain/embedding/config.py) under embedding directory.

```python
# Text embedding
textencoder_config = {
    'model': 'sentence_transformers_model_name',
    'norm': True  # Set as False to disable extra normalization after embedding
}
```

You can find more model names for sentence embedding at [SBert](https://www.sbert.net/docs/pretrained_models.html).


## Store

[Mandatory]:

Configurations for each store service is set up via [config.py](https://github.com/zilliztech/akcio/blob/main/src_langchain/store/config.py) under store directory.
You need to check if your services are available using default values:

```python
import os

USE_SCALAR = False # set as True to enable scalar store

# Vector db configs
vectordb_config = {
    'connection_args': {
        'uri': os.getenv('MILVUS_URI', 'https://localhost:19530'),
        },
        # 'user': os.getenv('MILVUS_USER', 'user_name'),
        # 'password': os.getenv('MILVUS_PASSWORD', 'password_goes_here'),
        # 'secure': True,
        'top_k': 10,
        'index_params': {
            'metric_type': 'IP',
            'index_type': 'IVF_FLAT', # 'AUTOINDEX' for zilliz cloud
            'params': {'nlist': 1024}
            }
}

# Scalar db configs
scalardb_config = {
    'connection_args': {
        'hosts': os.getenv('ES_HOSTS', 'https://localhost:9200'),
        'ca_certs': os.getenv('ES_CA_CERTS', None),
        'basic_auth': (os.getenv('ES_USER', 'user_name'), os.getenv('ES_PASSWORD', 'es_password'))
        },
}

# Memory db configs
memorydb_config = {
    'connect_str': os.getenv('PG_URI', 'postgresql://postgres:postgres@localhost/chat_history')
}
```

[Optional]:

If you need to change configuration of stores, you can modify the configuration file. Some arguments supports to be set as environment variables. Please note that environment value always has a higher priority than values in configuration file.

```shell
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

## DataLoader

[Optional]:

By default, DataParser splits a document into chunks with size of 300 and uses GPT-3.5 to extract questions.

To configure the module, you can modify [config.py](https://github.com/zilliztech/akcio/blob/main/src_langchain/data_loader/config.py) under the data_loader directory.

```python
dataparser_config = {
    'chunk_size': 300
}

questiongenerator_configs = {
    # 'model_name': 'gpt-3.5-turbo',
    'temperature': 0,
}
```