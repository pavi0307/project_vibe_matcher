# Vibe Matcher – Mini Recommendation System  
*A lightweight semantic recommendation prototype for Nexora Assessment*

---

## Overview
Vibe Matcher is a mini recommendation system designed to match a user’s *vibe query* (e.g., “energetic urban chic”) to the most relevant fashion product descriptions.  
It uses semantic embeddings and cosine similarity to identify the top-3 most relevant matches.  

This project demonstrates end-to-end understanding of data preparation, embedding generation, vector similarity search, evaluation, and reflection — packaged into a clean, reproducible workflow.

---

## Objective
- Accept a natural language vibe query  
- Convert product descriptions into numeric embedding vectors  
- Compute cosine similarity between query and all products  
- Retrieve the top-3 closest matches with similarity scores  
- Measure and report system latency and evaluation metrics  

---

## Dataset
A mock dataset of 5–10 fashion products was created, containing:
- `name`
- `description`
- `tags` (e.g., `["boho", "cozy", "minimal"]`)

This compact dataset helps focus on methodology rather than data volume.

---

## Model Used

### Embedding Model
```
openai/text-embedding-3-small
```

**Accessed via:** OpenRouter API (OpenAI-compatible endpoint)

This model provides high-quality semantic embeddings with low latency and is fully aligned with OpenAI’s embedding API specifications.

---

## Why OpenRouter?
The assignment required the use of the OpenAI API (free tier).  
However, since direct OpenAI free-tier access is unavailable, OpenRouter was used as a fully compatible alternative exposing the same embedding models and endpoints.  

No non-OpenAI or generative fallback models were used, ensuring compliance and authenticity.

---

## Tech Stack
| Component | Tool / Library |
|------------|----------------|
| Language | Python |
| Data Handling | Pandas |
| Math & Similarity | NumPy, Scikit-learn |
| Embeddings | OpenRouter (OpenAI-compatible API) |
| Performance | timeit (for latency measurement) |

---

## Implementation Steps

### 1. Data Preparation
- Created a mock dataset of products with detailed descriptions and vibe-related tags.  

### 2. Embedding Generation
- Generated embeddings for both product descriptions and user queries using `text-embedding-3-small`.

### 3. Vector Similarity Search
- Computed cosine similarity between the query vector and product vectors.  
- Ranked and returned the top-3 most relevant products.

### 4. Evaluation
- Tested with three sample queries.  
- Defined similarity threshold > 0.70 as a “good match.”  
- Measured average latency across all runs.

### 5. Reflection
- Documented insights, edge cases, and improvement ideas (e.g., adding fine-tuned embeddings, larger datasets, or personalization layers).

---

## Example Output
```
Query: "energetic urban chic"
Top Match: Streetwear Black Jacket — similarity: 0.83
Average Latency: ~0.53 seconds
```

---

## How to Run the Notebook
1. Open the Google Colab notebook below:  
   **[Open Vibe Matcher Notebook](https://colab.research.google.com/drive/1kHFGsQusVHDqXWs7wVuPdmdzSYO1dIp6?usp=sharing)**  

2. Install dependencies:
   ```bash
   pip install openai numpy pandas scikit-learn
   ```

3. Insert your OpenRouter API key:
   ```python
   OPENROUTER_API_KEY = "your_key_here"
   ```

4. Run all cells sequentially.  
5. Observe similarity scores, ranked matches, and latency metrics in the output.

---

## Deliverables
- Google Colab Notebook (with outputs)  
- README.md (this file)  
- Introductory paragraph  
- Reflection notes  
- Three query results  
- Latency evaluation  

---

## Reflection
The project successfully demonstrates how lightweight semantic matching can power simple recommendation engines.  
Future improvements could include:
- Expanding dataset diversity  
- Integrating multimodal embeddings (e.g., image + text)  
- Adding user feedback loops for continuous learning  

---

**Author:** Govindaswamy Pavithra 
**Project:** Vibe Matcher – Nexora Mini Assessment  
**Platform:** Google Colab  
