# Create your own Search Engine Workshop

Build a local search engine powered by **AWS OpenSearch** and **AWS Bedrock** — with an optional LLM layer that answers questions from your uploaded PDFs.

---

## ⚠️ Important Cost Warning

> **Delete your OpenSearch instance when you are done with this workshop.**  
> AWS charges for running OpenSearch domains. Leaving it running after the workshop will result in charges to your AWS account.

---

## Prerequisites

Before opening the notebook, you need to set up two things in your AWS console:

1. An **IAM User** with programmatic access (you'll need the Access Key ID and Secret Access Key)
2. An **OpenSearch Serverless Collection** (you'll need the Domain endpoint)

---

## Part 1: Creating an IAM User

### Step 1 — Open IAM in the AWS Console

1. Log in to the [AWS Management Console](https://console.aws.amazon.com).
2. In the search bar at the top, type **IAM** and select it.

### Step 2 — Create a new user

1. In the left sidebar, click **Users**, then click **Create user**.
2. Enter a username (e.g., `opensearch-workshop-user`).
3. Click **Next**.

### Step 3 — Set permissions

Attach the following managed policies to grant the necessary access:

| Policy Name | Purpose |
|---|---|
| `AmazonOpenSearchServiceFullAccess` | Manage and query OpenSearch |
| `AmazonBedrockFullAccess` | Call Bedrock LLM models |

To attach policies:
1. Select **Attach policies directly**.
2. Search for each policy name above and check the box next to it.
3. Click **Next**, then **Create user**.

### Step 4 — Generate Access Keys

1. Click on the newly created user from the Users list.
2. Go to the **Security credentials** tab.
3. Scroll down to **Access keys** and click **Create access key**.
4. Select **Application running outside AWS** as the use case.
5. Click **Next**, then **Create access key**.
6. **Copy and save both values immediately** — the Secret Access Key is only shown once:
   - `Access Key ID`
   - `Secret Access Key`

---

## Part 2: Creating an OpenSearch Serverless Collection

This workshop uses **Amazon OpenSearch Serverless**, which is simpler to set up than a provisioned domain and better suited for short-lived workshop use.

### Step 1 — Navigate to OpenSearch Serverless

1. In the AWS Console search bar, type **OpenSearch** and select **Amazon OpenSearch Service**.
2. In the left sidebar, under **Serverless**, click **Collections**.
3. Click **Create collection**.

### Step 2 — Configure collection settings

Fill in the form as follows:

| Field | Value |
|---|---|
| **Collection name** | `workshop-search` (or any name you like) |
| **Collection type** | **Search** — for full-text search powering applications |
| **Deployment type** | Uncheck **Enable redundancy** to reduce costs for this workshop |
| **Collection creation method** | **Easy create** |

The Easy create method automatically configures:
- **Encryption**: AWS owned key
- **Network access**: Public
- **Authentication**: IAM only
- **OpenSearch UI admin**: your current IAM root/user ARN

### Step 3 — Review and create

1. Click **Next** through the optional semantic enrichment step (not needed for this workshop).
2. Review the settings on the final page.
3. Click **Create collection**.

### Step 4 — Wait for the collection to become Active

The collection will take 1–2 minutes to initialize. Once the status shows **Active**, click on the collection name.

### Step 5 — Copy the endpoint

On the collection detail page, find the **Endpoint** (also called the Domain endpoint). It looks like:

```
https://abcdefg1234567890.us-east-1.aoss.amazonaws.com
```

Copy everything **after** `https://` — you will paste the hostname only (without the `https://` prefix) into the notebook.

---

## Part 3: Running the Notebook

### Step 1 — Open the notebook

Open `AWS_Local_Search_Engine_Workshop.ipynb` in [Google Colab](https://colab.research.google.com) or your preferred Jupyter environment.

### Step 2 — Install dependencies

Run the first code cell to install the required packages:

```python
!pip install opensearch-py requests-aws4auth boto3
!pip -q install gradio
!pip -q install pymupdf
```

### Step 3 — Enter your credentials

In the credentials cell, replace the `...` placeholders with your values:

```python
host = "abcdefg1234567890.us-east-1.aoss.amazonaws.com"
       # ← Paste your endpoint WITHOUT the "https://" prefix

access_key = "AKIAIOSFODNN7EXAMPLE"        # ← Your Access Key ID
secret_access_key = "wJalrXUtnFEMI/K7MDENG/..."  # ← Your Secret Access Key

region = "us-east-1"   # ← Change to match the region of your collection
service = "es"
```

> **Note:** If you created your OpenSearch Serverless collection (not a provisioned domain), set `service = "aoss"` instead of `"es"`.

### Step 4 — Verify the connection

Run the connection verification cell. It creates an OpenSearch client using your credentials and prints cluster metadata. If you see JSON output with cluster name and version info, you are connected.

### Step 5 — Create the index

Run the index creation cell once. This defines the schema (mappings) for how your document data will be stored in OpenSearch:

```python
client.indices.create(index="documents", body=index_body)
```

> Only run this cell once — running it a second time will throw an error saying the index already exists.

### Step 6 — Upload your PDFs

Run the Gradio cell to launch a file upload UI. Click the upload area, select one or more PDF files, and submit. Files are saved to `/content/uploads/` in the notebook runtime.

Alternatively, if using Google Colab, you can upload files manually using the Files panel on the left sidebar (right-click → Upload) and place them in `/content/uploads/`.

### Step 7 — Parse and chunk the text

Run the text chunking cell. It will:
- Extract text from each PDF page using PyMuPDF
- Clean up whitespace and formatting
- Split text into overlapping 1,200-character chunks (with 200-character overlap) for better search accuracy
- Convert each chunk into an OpenSearch document ready for bulk indexing

### Step 8 — Bulk index into OpenSearch

Run the bulk indexing cell to send all prepared document chunks to your OpenSearch collection at once.

### Step 9 — Search your documents

In the search cell, replace the `...` with a topic you want to look up:

```python
query = "explain how recursion works"
```

Run the cell to see the top 5 most relevant chunks from your uploaded PDFs.

### Step 10 (Bonus) — Ask questions with an LLM

Run the Bedrock cell to enable the AI Overview feature. It:
1. Retrieves relevant chunks from OpenSearch based on your prompt
2. Sends those chunks as context to Google Gemma 3 (hosted on AWS Bedrock)
3. Returns a cited, document-grounded answer

Replace the prompt with your own question:

```python
prompt = "What is a binary search tree?"
```

> **Note:** AWS Bedrock model access must be enabled for `google.gemma-3-12b-it` in your account. Go to **AWS Bedrock → Model access** in the console and request access if you haven't already.

---

## Cleanup

When you are finished with the workshop:

1. Go to **AWS Console → OpenSearch Service → Serverless → Collections**.
2. Select your collection and click **Delete**.
3. Confirm deletion.

This stops all charges associated with the collection.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `AuthorizationException` when connecting | Check that your IAM user has `AmazonOpenSearchServiceFullAccess` and that your access keys are correct |
| `No PDFs found` error | Make sure you ran the Gradio upload cell and the files are saved to `/content/uploads/` |
| Index already exists error | The index creation cell was run more than once — this is safe to ignore |
| Bedrock `AccessDeniedException` | Enable model access for `google.gemma-3-12b-it` in the Bedrock console |
| `service` mismatch errors | Use `service = "aoss"` for Serverless collections, `service = "es"` for provisioned domains |
