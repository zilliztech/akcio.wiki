- [Build a Demo](#build-a-demo)
- [Play it Online](#play-it-online)

<p align='center'>
   <img src='https://github.com/towhee-io/data/raw/main/akcio/akcio_gradio.gif' width='60%'>
</p>

## Build a Demo

At a minimum, Akcio requires Large Language Model (LLM) API and a vector database to work properly. Before getting started, you need to have  an LLM API token at hand from one of the [supported LLM API providers] and a running vector database that Akcio can establish connection with.

For example, if you're using **default** modules, you should prepare:
- LLM: [OpenAI API Key](https://platform.openai.com/account/api-keys)(https://github.com/zilliztech/akcio/wiki/Configuration#llm).
- Vector Databases: [Milvus](https://milvus.io/docs) or [Zilliz Cloud vector database](https://zilliz.com/doc/quick_start) (currently only dedicated cluster is supported)

Follow steps below to build a demo with Gradio web UI:

1. Download

   ```shell
   $ git clone https://github.com/zilliztech/akcio.git
   $ cd akcio
   ```

2. Installation

   ```shell
   $ pip install -r requirements.txt
   ```

3. Configuration

   - Set up LLM API and the connection with a vector database:

      ```shell
      $ export OPENAI_API_KEY=your_keys_here  # Make sure your API key has access/credits for the selected service (default: gpt-3.5-turbo)
      $ export MILVUS_URI=https://localhost:19530  # For local-hosted Milvus at port 19530. If using Zilliz Cloud, replace with the endpoint shown on the cluster page.
      $ export MILVUS_USER=db_admin # Only required if using Zilliz Cloud vector database. User is "db_admin".
      $ export MILVUS_PASSWORD=your_cluster_password # Only required if using Zilliz Cloud vector database. Fill in the password for the cluster.
      $ export MILVUS_SECURE=True # Set to "True" if using Zilliz Cloud. Otherwise omit it or set to "False".
      $ export SQL_URI=sqlite:///./sqlite.db  # This will use SQLite with storage at ./sqlite.db
      ```

   - [Optional] Enable scalar store using Elastic:

      ```shell
      $ export USE_SCALAR=True
      $ export ES_CLOUD_ID=your_elastic_cloud_id
      $ export ES_USER=your_elastic_username
      $ export ES_PASSWORD=your_elastic_password
      ```

   Refer to [Configuration](https://github.com/zilliztech/akcio/wiki/Configuration) for more detailed instructions.


4. Start Gradio

   ```shell
   python gradio_demo.py --towhee
   # python gradio_demo.py --langchain
   ```

   <p align='center'>
      <img src='https://github.com/towhee-io/data/raw/main/akcio/gradio_run.png' width='60%'>
   </p>


5. Open in browser

   Open local or public url returned by step 4 to access the online demo.

## Play it Online

- Add project

   <table>
   <tr>
      <th align="center">
         Enter url
      </th>
      <th align="center">
         Upload file
      </th>
   </tr>
   <tr>
      <td width="40%">
         <img src="https://github.com/towhee-io/data/raw/main/akcio/gradio_add_url.png" />
      </td>
      <td width="42%">
         <img src="https://github.com/towhee-io/data/raw/main/akcio/gradio_add_file.png" />
      </td>
   </tr>
   </table>

- Start Conversation

   <p align='center'>
      <img src='https://github.com/towhee-io/data/raw/main/akcio/gradio_chat.png' width='50%'>
   </p>