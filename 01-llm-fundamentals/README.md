# Project 01: LLM Fundamentals

A hands-on implementation of Large Language Model (LLM) applications using Python and the Google Gemini API. This project explores LLM integration, prompt engineering techniques, structured output generation, and basic response evaluation.

## Project Overview

Large Language Models can understand and generate human language, follow instructions, and perform tasks through natural language prompts.

This project demonstrates how to interact with an LLM through an API and experiment with different prompting strategies to control and evaluate its responses.

## Objectives

- Connect to an LLM using an API.
- Build a reusable LLM interaction function.
- Understand zero-shot prompting.
- Implement few-shot prompting.
- Experiment with role-based prompting.
- Generate structured JSON responses.
- Compare weak and strong prompts.
- Perform basic LLM response evaluation.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Google Gemini API | LLM integration |
| Gemini Flash Lite | Text generation |
| Google Colab | Development environment |
| Pandas | Evaluation results and data handling |
| JSON | Structured output processing |

## Implementation

The notebook covers the following workflow:

1. Installing required libraries.
2. Importing dependencies.
3. Connecting to the Gemini API securely using Google Colab Secrets.
4. Making the first LLM API call.
5. Creating a reusable LLM function.
6. Implementing zero-shot prompting.
7. Implementing few-shot prompting.
8. Applying role-based prompting.
9. Generating and parsing structured JSON responses.
10. Comparing weak and strong prompts.
11. Performing basic keyword-based LLM evaluation.

## Prompt Engineering Experiments

| Technique | Description |
|---|---|
| Zero-Shot Prompting | Asking the model to perform a task without examples |
| Few-Shot Prompting | Providing examples to guide the model |
| Role-Based Prompting | Assigning a specific role to the model |
| Structured Output | Generating machine-readable JSON |
| Prompt Comparison | Evaluating differences between prompt styles |

## How to Run

1. Open `llm_fundamentals.ipynb` in Google Colab.
2. Install the required dependencies.
3. Add your Gemini API key to Colab Secrets using the name `GEMINI_API_KEY`.
4. Enable notebook access to the secret.
5. Run the notebook cells sequentially.
6. Review the generated responses and evaluation results.

**Security:** Never hardcode or upload API keys. Retrieve credentials securely through Colab Secrets.

## Evaluation

A basic keyword-based evaluation experiment tests model responses against predefined expected keywords.

The notebook calculates a keyword pass rate to demonstrate a simple evaluation workflow.

This is a preliminary evaluation technique, not a comprehensive measure of response accuracy or factual correctness.

## Key Learnings

- Connecting Python applications to hosted LLMs.
- Designing reusable LLM functions.
- Understanding prompt engineering strategies.
- Generating structured outputs for downstream processing.
- Comparing model responses across different prompts.
- Understanding the basics of LLM evaluation.

## Limitations

- Uses a hosted Gemini model rather than a locally deployed LLM.
- Evaluation relies on simple keyword matching.
- Prompt experiments use a small number of examples.
- Does not include advanced RAG, fine-tuning, or agent workflows.

## Future Improvements

- Explore embeddings and semantic search.
- Build Retrieval-Augmented Generation (RAG) applications.
- Implement advanced LLM evaluation techniques.
- Experiment with tool calling and AI agents.
- Develop end-to-end LLM applications.

---

**Next Project:** Embeddings & Semantic Search.
