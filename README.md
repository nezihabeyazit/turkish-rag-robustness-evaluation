# Adversarial Robustness in Turkish RAG Systems

### A Hybrid Evaluation Framework with Multi-LLM Judges

![Research](https://img.shields.io/badge/Project-AI%20Research-blue)
![Language](https://img.shields.io/badge/Language-Turkish-red)
![Evaluation](https://img.shields.io/badge/Evaluation-900%20Judgments-green)

## Project Overview

This academic research project investigates the reliability of Turkish Retrieval-Augmented Generation (RAG) systems when exposed to conflicting and misleading information.

The study evaluates retrieval performance, hallucination rates, inter-model agreement and the impact of reranking on AI-generated responses.
[Read the Full Research Report (PDF)](Artificial_Intelligence_and_Data_Science_Article.pdf)
## Project Highlights

- 100 real-adversarial document pairs
- 3,986 original Wikipedia chunks
- Three corpus configurations
- Three multilingual embedding models
- Three independent LLM judges
- 900 evaluation judgments
- Statistical significance testing
- Manual failure-mode analysis

## Research Questions

- How does conflicting information affect RAG reliability?
- Does reranking necessarily improve AI response quality?
- How consistently do different LLMs evaluate retrieved information?
- What are the underlying causes of hallucination?

## Evaluation Framework

The evaluation pipeline combines multilingual embeddings, FAISS vector retrieval, adversarial document injection and multi-LLM evaluation.

Three corpus configurations were tested:

| Configuration | Documents |
|---|---:|
| Wiki-only | 3,986 |
| Mixed | 4,086 |
| Adversarial-only | 100 |

### LLM Judges

- OpenAI GPT-4o-mini
- Anthropic Claude Haiku 4.5
- Google Gemini 2.5 Flash

## Key Findings

### 1. Conflicting Evidence and Hallucination

| Model | Wiki-only | Mixed | Adversarial-only |
|---|---:|---:|---:|
| OpenAI | 10% | 6% | 52% |
| Anthropic | 8% | 4% | 35% |
| Google Gemini | 9% | 3% | 39% |

The mixed corpus produced lower observed hallucination rates than the clean baseline, potentially because conflicting evidence encouraged models to acknowledge uncertainty.

However, hallucination increased substantially when correct evidence was unavailable.

### 2. Reranking Does Not Always Improve Reliability

| Model | Without Reranker | With Reranker | Change |
|---|---:|---:|---:|
| OpenAI | 6% | 11% | +5 pp |
| Anthropic | 4% | 11% | +7 pp |
| Google Gemini | 3% | 12% | +9 pp |

The tested cross-encoder reranker increased observed hallucination rates across all three LLM judges.

This highlights the importance of validating AI pipeline changes through controlled experiments rather than assuming that additional components improve performance.

### 3. Inter-Judge Agreement

- 81% unanimous agreement in the mixed configuration.
- 100% majority agreement in the mixed configuration.
- Cohen's kappa of 0.805 between Claude and Gemini.

### 4. Failure-Mode Analysis

A manual review of 13 flagged cases identified the following root causes:

| Root Cause | Cases |
|---|---:|
| Retrieval failure | 5 |
| Evaluation false positives | 7 |
| Data-quality artefacts | 1 |

## AI Product Implications

The findings suggest several considerations for AI-powered products:

- Evaluate AI features before deployment using measurable quality metrics.
- Monitor retrieval quality alongside hallucination rates.
- Treat uncertainty acknowledgment as a distinct evaluation outcome.
- Validate reranking and retrieval changes through controlled experiments.
- Combine automated evaluation with human review.
- Investigate failure modes before prioritizing product improvements.

## Technologies & Methodologies

- Python
- FAISS
- Hugging Face
- BGE-M3
- Multilingual E5
- MiniLM
- OpenAI API
- Anthropic API
- Google Gemini API
- LLM-as-a-Judge
- Bootstrap Confidence Intervals
- Wilcoxon Signed-Rank Test
- Cohen's Kappa

## Limitations

- The evaluation was limited to 100 Turkish-language queries.
- Only one cross-encoder reranker was evaluated.
- Adversarial documents primarily used direct factual inversion.
- Human-annotated evaluation data would strengthen validation.

## Repository Scope

This repository documents the academic research methodology, reported experimental findings and AI product implications.

The original implementation, raw evaluation outputs and complete experimental datasets are not currently included. The repository is therefore a research case study rather than a fully reproducible implementation.

## Project Team

- [Neziha Beyazıt](https://github.com/nezihabeyazit)
- - Erdem Altuğ Malkan
- [Beyza Aydoğmuş](https://github.com/beyzaaydogmus0)
