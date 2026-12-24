# Persian News RAG: Retrieval-Augmented Generation over Persian News

## 1. Project Overview

The goal of this project is to implement a lightweight Retrieval-Augmented Generation (RAG) system using a Persian news dataset.

The system follows a standard RAG pipeline. First, news articles are preprocessed and divided into smaller text segments (chunks). Next, different text representation and retrieval methods are applied to identify the most relevant news content for a given user query. Finally, the retrieved evidence is provided to a Large Language Model (LLM) to generate a context-grounded answer.

The project explores and compares three retrieval strategies: semantic, lexical, and hybrid retrieval.

## 2. Dataset

The data used in this project comes from the [Persian News Dataset](https://www.kaggle.com/datasets/amirzenoozi/persian-news-dataset) available on Kaggle.

Since the original dataset is relatively large, a smaller subset was selected to reduce computational requirements and make the implementation more practical.

The processed dataset used by the RAG pipeline is stored at:

`data/processed/news_subset.csv`

The original dataset is not included in this GitHub repository due to its large size. The data preparation and subset generation procedures are documented in the first notebook.

## 3. Data Preprocessing

The first stage involves preparing the raw news data for the retrieval pipeline. The following operations are performed:

- Loading the original news dataset.
- Selecting a manageable subset of news articles.
- Cleaning and normalizing Persian text.
- Standardizing selected Persian characters and removing unnecessary whitespace.
- Removing unsuitable or incomplete text records.
- Combining relevant textual fields to construct the final news content.
- Saving the processed dataset for subsequent stages.

The output of this stage is stored in `news_subset.csv`.

## 4. RAG System Implementation

In the second stage, the processed news articles are divided into smaller text chunks.

An overlapping chunking strategy is used to preserve contextual continuity between consecutive segments and reduce the risk of losing relevant information at chunk boundaries.

Three retrieval strategies are implemented.

### 4.1. Semantic Retrieval

Semantic retrieval uses the multilingual embedding model `intfloat/multilingual-e5-small` to transform news chunks and user queries into dense vector representations.

The generated embeddings are normalized and indexed using FAISS with the Inner Product similarity metric.

This approach aims to retrieve semantically related content, even when the query and the relevant document use different words or expressions.

### 4.2. Lexical Retrieval

Lexical retrieval uses TF-IDF (Term Frequency–Inverse Document Frequency) to represent the importance of individual terms and word combinations in the news collection.

Truncated SVD is subsequently applied to reduce the dimensionality of the lexical representations.

The resulting vectors are stored in a separate FAISS index to support similarity-based retrieval.

### 4.3. Hybrid Retrieval

Hybrid retrieval combines semantic and lexical representations using a weighted concatenation strategy.

This approach aims to benefit from both semantic similarity and lexical matching, providing a complementary representation of the news content.

A separate FAISS index is constructed for the resulting hybrid embeddings.

## 5. Answer Generation

After retrieving the most relevant chunks, their content is incorporated into a structured prompt and passed to a Large Language Model.

The prompt instructs the model to answer the user's question based on the retrieved evidence and avoid introducing unsupported information.

This stage completes the RAG pipeline by connecting information retrieval with context-grounded answer generation.

## 6. System Evaluation

The third stage evaluates the implemented retrieval strategies using six manually prepared Persian questions.

Each question is processed using all three retrieval methods:

- Semantic Retrieval
- Lexical Retrieval
- Hybrid Retrieval

This results in 18 retrieval runs in total.

The evaluation considers two main aspects:

- **Evidence Retrieval:** Whether relevant supporting evidence appears among the top five retrieved chunks (Top-5).
- **Answer Quality:** Whether the generated answer is considered acceptable based on manual inspection.

To reduce computational costs and LLM API consumption, answer generation is performed using the hybrid retrieval strategy by default.

Consequently, all three retrieval methods are compared at the retrieval level, while the generated-answer evaluation focuses on the hybrid approach.

The evaluation questions, retrieval outputs, answer results, and evaluation summaries are stored in the `evaluation/` directory. A consolidated evaluation report is available at `docs/evaluation_report.md`.

## 7. Project Structure

The repository is organized into the following directories:

- `data/raw/`: Location for the original dataset.
- `data/processed/`: Stores the cleaned and selected news subset.
- `evaluation/`: Contains evaluation questions, retrieved evidence, generated answers, and evaluation results.
- `notebooks/`: Contains the three notebooks covering data preparation, RAG implementation, and system evaluation.
- `docs/`: Contains project documentation and evaluation reports.
- `artifacts/`: Stores generated chunks, FAISS indexes, embedding-related models, and configuration files.
- `archive/`: Contains the original consolidated notebook used during development.

## 8. How to Run the Project

There are two ways to explore and execute this project.

### Option 1: Run the Complete Pipeline

For users who prefer to execute the entire workflow in one place, the consolidated notebook in the `archive/` directory is recommended.

It contains the original end-to-end implementation, including data preparation, embedding generation, FAISS index construction, retrieval, answer generation, and evaluation.

This is the recommended option for a single, sequential execution of the project.

**Note:** Running the complete pipeline from scratch may require additional computational resources, internet access, and LLM API quota. Previously generated artifacts and evaluation results are also available in the repository, so some expensive operations can be skipped when appropriate.

### Option 2: Explore the Separated Notebooks

For a more structured and modular experience, the three notebooks in `notebooks/` are recommended:

1. `01_prepare_data.ipynb` – Dataset preparation and preprocessing.
2. `02_build_rag_baseline.ipynb` – Chunking, embedding generation, FAISS indexing, retrieval, and answer generation.
3. `03_evaluate_and_report.ipynb` – Evaluation, result analysis, and reporting.

The notebooks are separated according to the three main stages of the assignment, making the implementation easier to understand, inspect, and reproduce.

## 9. Limitations

Despite demonstrating the main components of a RAG pipeline, this implementation has several limitations:

- The system operates on a subset of the original Persian news dataset.
- The evaluation is limited to six manually designed questions.
- Evidence relevance and answer acceptability are assessed through manual judgments.
- Retrieval quality depends on the embedding models, chunking strategy, and quality of the source documents.
- Answer generation is evaluated primarily with the hybrid retrieval strategy.
- The use of a dimensionality-reduced TF-IDF representation may result in some loss of lexical information.
- The results should be interpreted as an initial experimental evaluation rather than a comprehensive benchmark.

## 10. Potential Future Improvements

Several directions could be explored to improve the system:

- Increasing the number and diversity of evaluation questions.
- Experimenting with stronger embedding models specifically suited to Persian text.
- Evaluating alternative chunking strategies and chunk sizes.
- Exploring more advanced hybrid retrieval and score-fusion techniques.
- Introducing automated evaluation metrics for retrieval and generated answers.
- Comparing different LLMs for answer generation.
- Implementing reranking to improve the relevance of retrieved evidence.
- Evaluating the system on a larger portion of the original dataset.

---

**Project Summary:** This project demonstrates an end-to-end Persian news RAG pipeline, combining semantic and lexical representations, FAISS-based vector retrieval, hybrid search, and LLM-based answer generation. It also provides a small-scale evaluation framework for comparing retrieval strategies and analyzing their limitations.
