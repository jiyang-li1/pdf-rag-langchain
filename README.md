# PDF question answering with RAG

[project.ipynb](project.ipynb) shows how retrieval-augmented generation (RAG) works on your own PDFs. Ask a question, inspect the passages the retriever selected, and compare the answer with the original pages.

## How it works

```mermaid
flowchart TD
    A["PDFs and indexing settings"] --> B{"Matching local cache?"}
    B -->|Yes| C["Restore vectors, passages and sources"]
    B -->|No| D["Extract text and split each page"]
    D --> E["Google document embeddings"]
    E --> F["Build FAISS index and save cache"]
    C --> G["Local FAISS index"]
    F --> G
    Q["Question"] --> H["Google query embedding"]
    H --> G
    G --> I["Top 3 passages with page references"]
    I --> J["Groq"]
    Q --> J
    J --> K["Answer with citations"]
```

1. **Extract text.** pdfplumber reads each PDF in `data/` one page at a time. Scanned pages need OCR before the notebook can read them.
2. **Split pages.** LangChain splits each page into chunks of up to 1,000 characters with up to 200 characters of overlap. Each chunk keeps its filename, page number, and position on the page.
3. **Build or restore the index.** On the first run, Google generates a 768-dimensional embedding for each chunk. Later runs can restore the FAISS index locally from the saved vectors.
4. **Answer questions.** The retriever embeds the question and finds the three closest chunks. Groq receives those excerpts and a prompt asking for an answer with filenames and page numbers. Check the citations against the original PDFs.

## Quick start

Use Python 3.12 and VS Code with the Python and Jupyter extensions. Run these commands in PowerShell from the project root.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
if (!(Test-Path data)) { New-Item -ItemType Directory data }
```

### Configure your API keys

The setup commands copy [.env.example](.env.example) only if a local `.env` does not already exist. Open `.env` in the project root and fill in the values after the equals signs.

```dotenv
GOOGLE_API_KEY=
GROQ_API_KEY=
```

| Variable | Where to get a key | Used for |
| --- | --- | --- |
| `GOOGLE_API_KEY` | [Google AI Studio](https://aistudio.google.com/apikey) | Document and query embeddings |
| `GROQ_API_KEY` | [Groq Console](https://console.groq.com/keys) | Answer generation |

Keep the tracked template empty. Restart the notebook kernel after editing `.env`. Values already set in the shell take precedence over the file.

### Run the notebook

1. Open the project root in VS Code so the notebook can find `.env` and `data/`.
2. Place one or more PDFs directly in `data/`. Use only documents you have permission to share with the API providers.
3. Open [project.ipynb](project.ipynb), select the `.venv` kernel, and run the cells in order. The first code cell contains the model names and retrieval settings.
4. Replace the question in the last cell and rerun that cell to reuse the index.

**Privacy and costs.** Building a new index sends all extracted text to Google. Even with a cached index, each question goes to Google for embedding and to Groq along with the retrieved text, filenames, and page numbers. API calls may incur charges.

## Example questions and answers

These examples illustrate the expected behavior with a fictional one-page PDF named `workshop.pdf`. They are not live model outputs. To try them, put the following text in a PDF of that name and use it as the only file in `data/`.

> The Python workshop meets in Room 204 on Thursday at 10 AM. Bring a laptop with Python 3.12 installed.

| Question | Example answer |
| --- | --- |
| When and where is the workshop? | Thursday at 10 AM in Room 204 (workshop.pdf, p. 1). |
| What should I bring? | Bring a laptop with Python 3.12 installed (workshop.pdf, p. 1). |
| How much does registration cost? | The supplied passage does not mention a registration fee. |

## Reuse the FAISS index

Run the notebook from the top after a kernel restart or a change to the PDFs. Look for `Loaded the cached FAISS index.` to confirm that the notebook skipped PDF extraction and document embedding.

| Change | Result |
| --- | --- |
| Restart the kernel or change the question, Groq model, or `TOP_K` | Reuse the saved vectors |
| Add, remove, rename, or edit a PDF | Rebuild the entire index |
| Change the embedding model, vector dimension, chunk size, or overlap | Rebuild the entire index |
| Missing cache or failed checksum | Rebuild and replace the cache |

Set `FORCE_REBUILD = True` in the first code cell to refresh the index after changing extraction logic. Reset it to `False` after the rebuild.

The local file `faiss_pdf_index/chunks-v1.cache` contains full passages, source metadata, and vectors in FAISS row order. Keep it private. The notebook restores the flat index from these rows without loading pickle files. Older `index.faiss` and `index.pkl` files are left untouched. The first run with this cache format requires a fresh build.

## Inspect the retrieved passages

```python
print(ask_pdf("What is the role of the Python Virtual Machine?", show_context=True))
```

If the answer misses a detail, check whether the printed passages contain it. To try a different number of passages without rebuilding the index, run the following line in a new cell and ask the question again.

```python
retriever = vector_store.as_retriever(search_kwargs={"k": 5})
```

## Before committing

Keep credentials in your local `.env`. Git ignores this file, PDFs, generated indexes, and the virtual environment. A ZIP of the entire project directory can still include these files.

Clear all notebook outputs and save before staging changes. Review `git diff --cached` for credentials, document text, and error messages before committing.
