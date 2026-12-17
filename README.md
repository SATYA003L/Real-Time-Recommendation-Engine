
# Real-Time Recommendation Engine

### A Leakage-Aware Two-Stage Recommendation System

A machine learning recommendation engine designed to generate personalized recommendations using neural retrieval, collaborative filtering, content-based retrieval, and learning-to-rank techniques.

This project explores how large product catalogues can be searched efficiently and how relevant items can be ranked for individual users through a two-stage recommendation architecture.

> **Project status:** Open-source foundation integrated for study and further development. Independent implementation changes and performance improvements will be documented as they are completed.

## Problem Statement

Modern platforms such as Amazon, Netflix, and Spotify operate with large catalogues and diverse user preferences.

Recommending relevant items to every user presents several challenges:

- Searching through large item catalogues efficiently.
- Understanding individual user preferences.
- Handling new items with limited interaction history.
- Ranking retrieved candidates accurately.
- Maintaining consistency between offline model evaluation and online serving.

This project explores a scalable recommendation pipeline that addresses these challenges through multiple retrieval strategies and a machine learning ranking model.

## Proposed Solution

The system follows a two-stage recommendation architecture.

**Stage 1: Candidate Retrieval**

Multiple retrieval techniques identify potentially relevant items from the catalogue:

- Two-Tower Neural Network
- FAISS similarity search
- Item Collaborative Filtering
- Popularity-Based Retrieval
- TF-IDF Content-Based Retrieval

**Stage 2: Candidate Ranking**

The retrieved candidates are combined, processed through feature engineering, and ranked using LightGBM LambdaRank.

The system returns the top-K recommendations for a user.

## System Architecture

```mermaid
flowchart TD
    A[User Interaction History]

    A --> B[Two-Tower Model]
    A --> C[Item Collaborative Filtering]
    A --> D[Popularity Retrieval]
    A --> E[TF-IDF Content Retrieval]

    B --> F[FAISS Similarity Search]
    F --> G[Candidate Fusion]

    C --> G
    D --> G
    E --> G

    G --> H[RRF Fusion and Deduplication]
    H --> I[Top 200 Candidates]
    I --> J[Feature Engineering]
    J --> K[LightGBM LambdaRank]
    K --> L[Top-K Recommendations]

    L --> M[FastAPI]
    M --> N[Redis Cache]
    M --> O[Prometheus Monitoring]
    M --> P[SQLite Feedback Log]
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Machine Learning | LightGBM, Scikit-learn |
| Vector Search | FAISS |
| Recommendation Techniques | Two-Tower, ItemCF, TF-IDF |
| Backend | FastAPI |
| Caching | Redis |
| Database | SQLite |
| Monitoring | Prometheus, Grafana |
| Deployment | Docker |
| Testing | Pytest, Ruff |

## Dataset

The original research implementation uses the public Amazon Reviews 2018 Video Games 5-core dataset.

Dataset sources:

- [Amazon Video Games Interactions](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_v2/categoryFilesSmall/Video_Games_5.json.gz)
- [Amazon Product Metadata](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_v2/metaFiles2/meta_Video_Games.json.gz)

Ratings of at least 3 are treated as positive implicit-feedback proxies.

## Key Components

### 1. Two-Tower Neural Network
Learns user and item representations independently and maps them into a shared embedding space.

### 2. FAISS
Performs efficient nearest-neighbour similarity search over item embeddings.

### 3. Collaborative Filtering
Identifies item relationships using historical user interaction patterns.

### 4. Content-Based Retrieval
Uses TF-IDF representations of item metadata to retrieve relevant products, including items with limited interaction history.

### 5. Candidate Fusion
Combines candidates from multiple retrieval channels using Reciprocal Rank Fusion (RRF).

### 6. LightGBM LambdaRank
Uses engineered user-item features to produce a final ranked recommendation list.

### 7. Recommendation API
FastAPI exposes recommendation endpoints, while Redis supports caching and Prometheus supports monitoring.

## Repository Structure

| Directory | Purpose |
|---|---|
| `src/recsys/data` | Dataset preparation and preprocessing |
| `src/recsys/retrieval` | Candidate retrieval models |
| `src/recsys/ranking` | Candidate fusion and ranking |
| `src/recsys/serving` | API, caching and feedback |
| `configs` | Experiment and serving configurations |
| `tests` | Automated tests |
| `results` | Experiment outputs and evaluation |
| `deploy` | Deployment and monitoring configuration |
| `scripts` | Experiment and execution scripts |

## Evaluation Metrics

The recommendation pipeline is designed to be evaluated using:

- Recall@K
- Precision@K
- NDCG@K
- Catalog Coverage
- Candidate Retrieval Recall
- API Latency
- Throughput

Original upstream research reports a four-channel Candidate Recall@200 of 24.20% and content-aware validation NDCG@10 of 3.85%. These are upstream-reported results and have not yet been independently reproduced in this repository.

## Future Improvements

The following are planned areas of investigation:

- Improve cold-start recommendations.
- Experiment with sentence embeddings for content retrieval.
- Explore sequential recommendation models.
- Improve recommendation diversity and catalogue coverage.
- Evaluate retrieval and ranking performance under different candidate budgets.
- Benchmark API latency and throughput.
- Extend automated testing and deployment validation.

## Acknowledgements

This project uses the open-source foundation of:

[two-stage-recommendation-system](https://github.com/cez0729/two-stage-recommendation-system)

The original implementation, research, and contributions are credited to the upstream project contributors.

The original MIT licence and copyright notice are preserved in this repository.

## Licence

This project retains the MIT licence from the upstream repository. Refer to the [LICENSE](LICENSE) file for the complete licence terms and copyright notice.
