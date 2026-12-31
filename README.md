# AI PDF Chatbot

A Google Colab-oriented Retrieval-Augmented Generation (RAG) project that allows users to upload a PDF and ask questions about its contents. The application extracts page text, splits it into overlapping chunks, stores embeddings in ChromaDB, retrieves relevant passages, and generates an answer with page references.

## Features

- Upload a PDF through a Gradio interface.
- Extract text page by page with PyPDF2.
- Split extracted text into overlapping chunks.
- Create semantic embeddings with `all-MiniLM-L6-v2`.
- Store and retrieve chunks using ChromaDB.
- Generate context-grounded answers with the Zephyr 7B Beta model.
- Include source page numbers in the prompt.

## Tech stack

Python · PyPDF2 · Sentence Transformers · ChromaDB · Hugging Face Transformers · PyTorch · BitsAndBytes · Gradio

## Project structure

```text
ai-pdf-chatbot/
├── AI_pdf_chatbot.ipynb
├── README.md
└── requirements.txt
```

## Run in Google Colab

1. Upload `AI_pdf_chatbot.ipynb` to Google Colab.
2. Select a GPU runtime: **Runtime → Change runtime type → T4 GPU** (availability depends on your Colab account).
3. Run the notebook cells from top to bottom.
4. When the Gradio interface starts, upload a PDF and ask a question.

## Important compatibility notes

- The notebook loads `HuggingFaceH4/zephyr-7b-beta` in 4-bit mode. This requires a compatible GPU/runtime and the relevant CUDA/ bitsandbytes support.
- The notebook currently uses a temporary in-memory ChromaDB client; uploaded document collections are not persistent across runtime resets.
- The current Gradio app uses `share=True`, which creates a temporary public share link. Do not upload private or confidential PDFs when using a public share link.
- Scanned/image-only PDFs may not yield text because the current extraction path does not include OCR.
- This repository documents the notebook implementation; it has not yet been independently tested in a fresh runtime.

## Dependencies

Install the packages listed in `requirements.txt`. For the smoothest experience, run in Google Colab with a compatible GPU runtime.

## Responsible use

Use documents you have permission to process. Do not upload confidential documents to a publicly shared demo.

## License

Add a license before reuse or redistribution. No license is specified yet.

## Screenshots

### PDF Chatbot Interface
![AI PDF Chatbot Interface](./pdf-chatbot-interface.png)

### Chatbot Answer Generation
![AI PDF Chatbot Answer](./pdf-chatbot-answer.png)


## Try the Project

[Open AI PDF Chatbot in Google Colab](https://colab.research.google.com/github/Kavya217485/ai-pdf-chatbot/blob/main/AI_pdf_chatbot.ipynb)

Run the notebook using a compatible GPU runtime to launch the chatbot.
