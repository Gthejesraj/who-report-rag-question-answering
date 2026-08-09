# WHO Document RAG Question Answering

This project is Part 1 of a second Generative AI coursework lab built in a Kaggle-style competition format. The task was to answer questions from a WHO document using retrieval-augmented generation and produce a submission CSV.

## Overview

The notebook builds a RAG pipeline over a PDF document. It extracts text chunks, captures figure/table references, renders PDF pages as images, combines BM25 and dense retrieval, reranks candidate chunks, and uses an OpenAI model to generate concise answers with supporting page references.

## What I Built

- Extracted PDF text with `pdfplumber`.
- Converted PDF pages into images for multimodal page context.
- Built hybrid retrieval with BM25 and BGE dense embeddings.
- Added cross-encoder reranking for stronger answer grounding.
- Added query reformulation using chat history.
- Generated answers and wrote a competition-style `submission.csv`.

## Results

The recorded lab run referenced a baseline configuration score of `0.40237` and generated answers for 14 questions. It also validates answer lengths and figure coverage before saving the submission.

## Project Structure

```text
.
├── PART_1_Team2.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The WHO PDF, question CSV, generated page images, API keys, and submission outputs are excluded from the repository. Place the required PDF and CSV at the paths expected in the notebook before running.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook PART_1_Team2.ipynb
```

You will need an `OPENAI_API_KEY` in your environment or entered when prompted by the notebook.
