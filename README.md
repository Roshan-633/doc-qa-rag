# doc-qa-rag

Question answering over company documents (manuals, policies, guides) in English and Japanese, with answers that cite the source file and page.

## Problem
Many Japanese companies still run on paper and PDF documents: employment rules, manuals, internal guides. Even after digitization, finding an answer means reading through long PDFs by hand. Some documents are scanned images, so their text cannot even be searched, and many companies keep the same documents in both Japanese and English.

## Approach
A retrieval-augmented generation (RAG) system:
1. Extract text from PDFs page by page (OCR for scanned pages), keeping the file name and page number.
2. Split the text into chunks and index them for keyword (BM25) and semantic (embedding) search.
3. For each question, retrieve the most relevant chunks and have an LLM answer **only from them**, citing `[file p.N]`, or reply that the answer is not in the documents.

**Plan:** build and evaluate the English version first, designed so Japanese can be added without redesign, then extend it to Japanese documents and questions.

## Status
In progress, stage R0 (scope and setup). Nothing below is implemented yet.

## Corpus
Planned: public PDFs such as government employment-rule documents and guides, product manuals and company reports, preferably ones published in both English and Japanese, plus a few scanned PDFs. The full list with source URLs will be added here. The PDFs themselves are not stored in this repo.

## Evaluation (planned)
A hand-written set of 40–60 questions with known answers and source pages, including questions whose answers are not in the documents.
- **Retrieval:** hit@k (k = 1, 3, 5), MRR
- **Answers:** correct / partially correct / wrong / hallucinated, refusal accuracy on unanswerable questions, citation accuracy
- **System:** seconds per answer, indexing time per document, memory use

## How to run
To be added.

## Limitations
To be added.