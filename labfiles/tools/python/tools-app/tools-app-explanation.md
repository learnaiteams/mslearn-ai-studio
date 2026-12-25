# Explanation of `tools-app.py`

This application creates an interactive travel assistant. It uploads travel brochure PDFs to a searchable vector store, then uses Azure authentication and the OpenAI Responses API to answer questions using file search and web search.

## 1. Imports and dependencies

```python
import glob
import os

from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from dotenv import load_dotenv
from openai import OpenAI
```

The imports provide the required functionality:

- `glob` finds PDF files that match a filename pattern.
- `os` clears the console and identifies the operating system.
- `DefaultAzureCredential` obtains Azure credentials from the current environment.
- `get_bearer_token_provider` creates an Azure token provider for authentication.
- `load_dotenv` loads configuration values from a `.env` file.
- `OpenAI` creates the client used to communicate with the Azure OpenAI endpoint.

## 2. Application entry point

```python
if __name__ == "__main__":
    main()
```

This calls `main()` only when the file is executed directly.

For example:

```powershell
python tools-app.py
```

When this file is imported by another Python program, `main()` does not run automatically.

## 3. Console setup and error handling

```python
def main():
    os.system("cls" if os.name == "nt" else "clear")

    try:
        ...
    except Exception as ex:
        print(ex)
```

The application starts by clearing the terminal:

- `cls` is used on Windows.
- `clear` is used on Linux or macOS.

The main application logic is inside a `try` block. If an authentication, configuration, upload, or API error occurs, the `except` block prints the exception message.

## 4. Load configuration and authenticate

```python
load_dotenv()

azure_openai_endpoint = os.getenv("AZURE_OPENAI_ENDPOINT")
model_deployment = os.getenv("MODEL_DEPLOYMENT")

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(),
    "https://ai.azure.com/.default",
)
```

The application loads environment variables from a `.env` file:

- `AZURE_OPENAI_ENDPOINT` contains the Azure OpenAI endpoint URL.
- `MODEL_DEPLOYMENT` contains the deployed model name.

Authentication is handled by `DefaultAzureCredential()`. It automatically tries available Azure login methods, such as Azure CLI credentials, environment credentials, managed identity, or Visual Studio/VS Code login.

The scope `"https://ai.azure.com/.default"` tells Azure which resource the application needs an access token for.

## 5. Create the OpenAI client

```python
openai_client = OpenAI(
    base_url=azure_openai_endpoint,
    api_key=token_provider,
)
```

This creates the client used to communicate with the Azure OpenAI endpoint.

- `base_url` specifies the endpoint URL.
- `api_key` receives the Azure token provider.
- The OpenAI library calls the token provider whenever authentication is needed.

The resulting `openai_client` is used to create a vector store, upload files, and send questions to the model.

## 6. Create the brochure vector store

```python
print("Creating vector store and uploading files...")

vector_store = openai_client.vector_stores.create(
    name="travel-brochures"
)
```

A vector store is a searchable collection of documents.

This code creates a vector store named `travel-brochures` and stores the returned object in `vector_store`. The object contains an ID that is later used to associate the uploaded brochures with the vector store.

## 7. Find and open the brochure PDFs

```python
file_streams = [
    open(f, "rb")
    for f in glob.glob("brochures/*.pdf")
]
```

This code:

1. Searches the `brochures` folder for files ending in `.pdf`.
2. Opens each PDF in binary read mode (`"rb"`).
3. Stores the open file objects in `file_streams`.

The files must be opened because the upload API needs their contents.

If no PDF files are found:

```python
if not file_streams:
    print("No PDF files found in the brochures folder!")
    return
```

The application displays an error message and stops the `main()` function.

## 8. Upload and process the brochures

```python
file_batch = openai_client.vector_stores.file_batches.upload_and_poll(
    vector_store_id=vector_store.id,
    files=file_streams,
)
```

This uploads all brochure files to the vector store.

- `vector_store_id` identifies the destination vector store.
- `files` contains the open PDF file objects.
- `upload_and_poll()` waits until the files have been uploaded and processed.

The returned `file_batch` contains upload information, including the number of successfully processed files.

## 9. Close files and report upload status

```python
for f in file_streams:
    f.close()

print(
    f"Vector store created with "
    f"{file_batch.file_counts.completed} files."
)
```

The open files are closed to release system resources.

The application then prints the number of successfully processed files. For example:

```text
Vector store created with 5 files.
```

## 10. Start the interactive conversation loop

```python
last_response_id = None

while True:
    input_text = input(
        '\nEnter a question (or type "quit" to exit): '
    )
```

The application starts an infinite conversation loop.

- `last_response_id` stores the ID of the previous response.
- `input()` asks the user for a question.
- The loop continues until the user enters `quit`.

The first request uses `last_response_id = None` because no previous response exists yet.

## 11. Validate user input

```python
if input_text.lower() == "quit":
    break

if len(input_text) == 0:
    print("Please enter a question.")
    continue
```

This section handles special input:

- `quit` exits the loop.
- `QUIT` and `Quit` also exit because the input is converted to lowercase.
- An empty input displays a message.
- `continue` skips the model request and asks for another question.

## 12. Send the question to the model

```python
response = openai_client.responses.create(
    model=model_deployment,
    instructions="""\
    You are a travel assistant that provides information on travel services available from Margie's Travel.
    Answer questions about services offered by Margie's Travel using the provided travel brochures.
    Search the web for general information about destinations or current travel advice.
    """,
    input=input_text,
    previous_response_id=last_response_id,
    tools=[
        {
            "type": "file_search",
            "vector_store_ids": [vector_store.id],
        },
        {"type": "web_search"},
    ],
)
```

This is the main model request.

### Model selection

```python
model=model_deployment
```

Uses the deployment name loaded from `MODEL_DEPLOYMENT`.

### Model instructions

The multiline `instructions` string tells the model to:

- Act as a travel assistant.
- Answer questions about Margie's Travel using the uploaded brochures.
- Use web search for general destination information or current travel advice.

### User question

```python
input=input_text
```

Sends the question entered by the user.

### Conversation continuity

```python
previous_response_id=last_response_id
```

Links the new request to the previous response.

- The first request uses `None`.
- Later requests use the previous response ID, allowing the model to maintain conversational context.

### Available tools

The `tools` list enables two tools:

- `file_search` searches the uploaded travel brochures.
- `web_search` searches the web for general or current information.

The model decides which tool to use based on the question.

## 13. Display the answer and preserve conversation state

```python
print(response.output_text)
last_response_id = response.id
```

This section:

- Prints the model's final textual response.
- Stores the current response ID for the next request.

The next question uses this saved ID as `previous_response_id`, allowing the conversation to continue.

## Overall application flow

```text
Load configuration
       ↓
Authenticate with Azure
       ↓
Create OpenAI client
       ↓
Create vector store
       ↓
Find brochure PDFs
       ↓
Upload and process PDFs
       ↓
Ask the user for a question
       ↓
Use file search and/or web search
       ↓
Print the model's answer
       ↓
Continue conversation or exit
```

In short, the application creates a searchable brochure collection and provides an interactive travel assistant that can answer questions using both the uploaded brochures and web search.

## Is this a RAG example?

Yes. This is an example of **Retrieval-Augmented Generation (RAG)**, but it uses a managed vector store rather than a separately configured vector database.

The RAG flow is:

```text
Brochure PDFs
    ↓
Upload and index in a managed vector store
    ↓
User asks a question
    ↓
Retrieve relevant brochure content
    ↓
Send the retrieved content and question to the model
    ↓
Generate an answer
```

### What the code does

1. It uploads brochure PDFs to a managed vector store.
2. It enables the `file_search` tool for that vector store.
3. When a question needs brochure information, the model retrieves relevant content.
4. The model uses the retrieved content as context and generates an answer.

The relevant code is:

```python
vector_store = openai_client.vector_stores.create(
    name="travel-brochures"
)
```

This creates the managed vector store.

```python
file_batch = openai_client.vector_stores.file_batches.upload_and_poll(
    vector_store_id=vector_store.id,
    files=file_streams,
)
```

This uploads and indexes the brochure files.

```python
tools=[
    {
        "type": "file_search",
        "vector_store_ids": [vector_store.id],
    },
    {"type": "web_search"},
]
```

This enables retrieval from the brochure vector store and also enables web search.

### It does not configure a separate vector database

The code does not connect to a separately configured vector database such as PostgreSQL with `pgvector`, Azure AI Search, Pinecone, Weaviate, Qdrant, or Milvus.

It also does not manually:

- Create embeddings
- Store vectors in a database
- Perform similarity searches
- Configure a database connection
- Specify an embedding model
- Write custom retrieval/query code

Those operations are handled internally by the managed OpenAI vector store and the `file_search` tool.

### Managed RAG versus custom RAG

This is **managed RAG**, not a low-level custom RAG implementation:

- **RAG architecture:** Yes.
- **Managed vector store:** Yes.
- **Separate vector database configuration:** No.
- **Manual embedding implementation:** No.
- **Manual retrieval implementation:** No.

The managed vector store performs the vector database role, so the application is still a RAG example even though there is no explicit vector database setup in the code.

### Web search makes it hybrid

The application also enables `web_search`. Therefore, it is a hybrid retrieval application:

- Brochure information is retrieved through RAG using `file_search`.
- General or current information can be retrieved through web search.

The application is fundamentally a RAG example, but answers may also use external web content.

## Who created the `file_search` and `web_search` tools?

The tools are **created and provided by OpenAI**, while **Microsoft Azure hosts them through the Azure endpoint**.

- OpenAI defines the `file_search` and `web_search` tools and the Responses API.
- Microsoft Azure provides the Azure-hosted API endpoint and integrates these tools into its Foundry/Azure service.
- The exact internal search backend is managed by the hosted service.
- Your Python code only enables the tools; it does not implement them.

The flow is:

```text
OpenAI defines the tools
        +
Microsoft Azure hosts the API endpoint
        =
Your model can call these built-in tools
```

The model decides when to use a tool, and the Azure/OpenAI hosted service executes it. You did not create these tools.
