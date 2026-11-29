# Sentence Rebuilder (Capstone)

Sentence Rebuilder is a browser-based NLP system that reconstructs incomplete English sentences using a Python language model service and a PHP backend.

This project served as my Bachelor Capstone project at Athabasca University (graduation March 2026).

A browser-based NLP application that reconstructs English sentences with missing words or letters using transformer-based language modeling and dictionary-assisted prediction. Built as a Bachelor of Science capstone project, the system combines a web frontend, PHP API, persistent Python inference service, and MariaDB storage—and was deployed and evaluated on a CPU-only server.

> **Project focus:** Applied NLP, full-stack development, machine-learning integration, deployment, performance optimization, and software engineering in a resource-constrained environment.

## Overview

English Sentence Rebuilder helps users recover incomplete English sentences. Users can enter sentences containing missing words (`___`) or missing letters (`_`), request the best prediction or multiple alternatives, and review confidence information and reconstructed output.

The project was designed around privacy-conscious server-side inference, modularity, transparency, and deployability without external AI APIs or dedicated GPU hardware.

## Features

- **Missing-word reconstruction** using transformer masked-language modeling
- **Missing-letter reconstruction** using dictionary matching and candidate ranking
- **Mixed input support** for sentences with word and letter gaps
- **Best prediction and Top 3 alternatives**
- **Context-aware candidate ranking** with contextual adjustments and domain-sensitive tie-breaking
- **Confidence scores** and prediction details to make results easier to interpret
- **Single-sentence and batch processing** with text, CSV, and JSON input support
- **Batch result export** to CSV and JSON
- **User accounts** with registration, login, logout, and profile management
- **Prediction history and metrics** for authenticated users
- **Guest mode** with browser-local history
- **Feedback reporting** for incorrect predictions, including categories and optional corrections
- **Responsive UI** with light/dark mode
- **Client-side caching** for repeated inputs

## Architecture

The application is organized into distinct layers with clear responsibilities:

```mermaid
flowchart TD
    A[Browser UI - HTML / CSS / JavaScript] -->|AJAX / JSON over HTTPS| B[PHP API - Apache]
    B -->|Local socket request| C[Python Client Bridge]
    C -->|TCP / JSON localhost| D[Persistent Python Inference Service]
    D --> E[ModernBERT + Tokenizer]
    D --> F[Dictionary + Context / Ranking Logic]
    B --> G[(MariaDB)]
    D --> H[Local Model & Dictionary Assets]
```

### Request lifecycle

1. The user submits an incomplete sentence from the browser.
2. JavaScript sends an asynchronous JSON request to a PHP endpoint.
3. PHP validates the request, session, and CSRF token, then invokes the Python bridge.
4. The bridge communicates with the persistent Python inference service over a local TCP socket.
5. The inference service performs prediction and returns structured JSON.
6. PHP optionally persists prediction history for authenticated users and returns the response.
7. The frontend renders reconstructed text, candidates, confidence information, and processing metadata.

Keeping the model loaded in a persistent service avoids the cost of initializing the model for each request.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript, Fetch / AJAX |
| Backend / API | PHP 8.1, Apache 2.4 |
| NLP / ML | Python 3.10, PyTorch, Hugging Face Transformers, ModernBERT |
| Database | MariaDB, PDO |
| Inter-process communication | Local TCP socket, JSON protocol |
| Deployment | Ubuntu 22.04 LTS, Oracle Cloud VM, system service |
| Security | CSRF protection, CORS allowlist, prepared SQL statements, password hashing, session validation, login rate limiting, input validation |

## NLP Pipeline

### Missing words

The system replaces missing-word markers with model mask tokens and uses ModernBERT's masked-language-model predictions. Candidate results are filtered, ranked, and adjusted using contextual signals. Multiple masked positions are handled using multi-mask inference to reduce redundant model calls.

### Missing letters

For incomplete words, the application combines:

- Pattern-based matching against a local English dictionary
- Candidate filtering based on the missing-letter pattern
- Model-derived probability signals where available
- Context-aware ranking and confidence normalization

### Mixed inputs

The pipeline identifies whether an input contains missing words, missing letters, or both, and applies the corresponding reconstruction logic.

## Engineering and Performance Work

A major part of the project was iterative optimization and deployment troubleshooting—not just model integration.

- **Persistent inference service:** Kept the model and dictionary in memory rather than reloading them per request.
- **Multi-mask inference:** Predicted multiple missing-word positions in a single model forward pass where applicable.
- **Runtime initialization improvements:** Optimized tokenizer/model initialization and reuse.
- **Caching:** Added in-memory LRU-style response and pattern caching.
- **Dictionary indexing:** Indexed dictionary candidates by word length and reused pattern lookups instead of repeatedly scanning the entire dictionary.
- **CPU thread tuning:** Configurable PyTorch thread settings to reduce contention on a small server.
- **Adaptive processing:** Faster internal processing paths for heavier mixed-mode requests when appropriate.
- **Deployment debugging:** Resolved environment, PHP database-driver, path, socket initialization, CORS, database configuration, confidence-calculation, and malformed-token issues.

## Evaluation Results

The system was tested on a small, diverse set of sentences. The thesis reports multiple scoring approaches because exact token matching and semantic evaluation measure different aspects of reconstruction.

### Accuracy

| Evaluation metric | Result | 90% target |
|---|---:|---|
| Exact-match accuracy | 79.2% | Not met |
| Semantic accuracy | 87.2% | Not met overall |
| Weighted accuracy | **92.1%** | Met |
| Missing-letter reconstruction | Approximately **95%** | — |

The target was achieved conditionally: performance was strongest on everyday language and moderately technical text, while highly specialized technical and historical vocabulary caused notable errors. The test set was limited in size, and the weighted scoring approach involves evaluator judgment; these results should therefore not be interpreted as a large-scale benchmark.

### Server-side optimization

| Measurement | Before optimization | After optimization |
|---|---:|---:|
| Average processing time | 8.23 s | 6.39 s |
| Improvement | — | **21% faster** |

The production environment was an Oracle Cloud VM with 4 virtual CPUs and 24 GB RAM, running on ARM architecture without a dedicated GPU. The thesis also reports GPU-equipped local testing being approximately 40–47% faster than the CPU-only server on the tested workloads. Hardware affected latency, not prediction quality; outputs were reported as nearly identical across the environments.

## Deployment Environment

The project was deployed and tested on:

- Ubuntu 22.04 LTS
- Apache 2.4
- PHP 8.1
- Python 3.10
- Oracle Cloud VM (4 vCPU, 24 GB RAM, ARM-based CPU)
- MariaDB
- Persistent Python inference service managed as a system service

The inference service communicates locally with the PHP application. Model assets and dictionary resources are stored on the server; the project does not depend on external inference APIs.

## Security Considerations

Security-related implementation includes:

- Environment-based configuration for sensitive values
- PDO prepared statements and parameter binding
- CSRF token validation for state-changing operations
- CORS origin allowlisting
- Password hashing
- Session regeneration and server-side session validation
- Login-attempt tracking and rate limiting
- Input validation and size limits
- Ownership checks for user-specific history and feedback records

## Limitations and Future Work

- The evaluation dataset is relatively small; broader testing is needed to establish generalizable performance.
- Highly specialized technical and historical vocabulary can be difficult to reconstruct.
- Dictionary-based letter reconstruction is constrained by dictionary coverage.
- Long inputs and multiple blanks increase inference time, particularly on CPU-only infrastructure.
- Weighted scoring is useful for semantic evaluation but includes subjective classification.
- User feedback is collected for analysis; an automated adaptive-learning mechanism is **not implemented**.

Potential next steps include expanding the evaluation corpus, improving dictionary coverage, domain adaptation or fine-tuning, additional language support, and GPU-enabled deployment for lower latency and higher concurrency.

## Repository Contents

The repository can be organized around the main application components:

```text
.
├── frontend/           # Browser interface (HTML, CSS, JavaScript)
├── backend/            # PHP API, authentication, history, feedback
├── python-service/     # Predictor, socket server, client bridge
├── assets/             # Model and dictionary assets (not necessarily committed)
├── database/            # Schema and setup scripts
├── tests/               # Test cases and evaluation data (where publishable)
└── README.md
```

## Academic Project

Bachelor of Science capstone project in Computing and Information Systems.

The project investigated whether a deployable, modular sentence-reconstruction application could reach high semantic accuracy while operating on ordinary server infrastructure, with privacy-conscious server-side processing and acceptable response times.

The full thesis contains the theoretical background, system design, implementation details, deployment process, test methodology, evaluation, discussion, and appendices. See the entire 87 page file present in the repository for detailed information. 
