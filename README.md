# Conditional Workflow College Assistant

A command-line college assistant built with LangGraph and LangChain. It classifies each student question as academic, fee-related, or general, retrieves context from the relevant PDF document for specialized questions, and generates a programme-aware response.

## Features

- Classifies queries as `academic`, `fee`, or `general`
- Routes academic questions to the academic handbook RAG pipeline
- Routes fee and payment questions to the fee structure RAG pipeline
- Answers general questions directly through the Groq LLM
- Personalizes responses for BCA, BBA, or B.Com (H) students
- Uses FAISS and sentence-transformer embeddings for document retrieval
- Includes a LangGraph workflow diagram in `cons.png`

## Workflow

```text
START
  -> Classifier
       -> Academic RAG -> Response -> END
       -> Fee RAG      -> Response -> END
       -> General       -> Response -> END
```

The classifier is implemented with an LLM prompt. Academic and fee queries are split into document chunks, stored in separate FAISS retrievers, and answered with the top four matching chunks. General queries do not perform retrieval.

## Knowledge Sources

- `academics_handbook.pdf` - programmes, attendance, examinations, grading, promotion rules, reappear policy, training, project work, course structure, and academic calendar
- `fee_structure.pdf` - annual fees, payment deadlines and methods, late fees, refunds, scholarships, and loan assistance

The PDFs contain the 2024-25 college information used by the retrieval pipelines.

## Requirements

- Python 3.10 or newer
- A Groq API key
- Internet access for downloading the embedding model and calling Groq

Python packages are listed in `requirements.txt`.

## Installation

```bash
git clone https://github.com/harish-kush/conditional-workflow-langgraph.git
cd conditional-workflow-langgraph

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```powershell
venv\Scripts\activate
```

Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

## Run

Start the assistant from the project root:

```bash
python conditional.py
```

Select a programme, then enter questions at the `You:` prompt. Type `exit` or `quit` to stop.

Example:

```text
Enter 1, 2 or 3 1
Great! You're set as a BCA student.
You: What is the minimum attendance requirement?
You: What is the annual fee for BCA?
You: Hello
```

## Project Structure

```text
.
├── academics_handbook.pdf  # Academic knowledge source
├── conditional.py          # LangGraph workflow and interactive CLI
├── cons.png                # Workflow architecture diagram
├── fee_structure.pdf       # Fee and scholarship knowledge source
├── requirements.txt        # Python dependencies
└── .gitignore
```

## Implementation Notes

- `HuggingFaceEmbeddings` loads `sentence-transformers/all-MiniLM-L6-v2`.
- `RecursiveCharacterTextSplitter` creates 800-character chunks with 100-character overlap.
- Each PDF retriever returns the four most relevant chunks for a query.
- `ChatGroq` uses `openai/gpt-oss-120b` with a temperature of `0.4`.
- The conversation state stores the selected programme, messages, route category, and retrieved context.
