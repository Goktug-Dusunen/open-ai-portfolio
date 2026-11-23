# Open AI Portfolio

[![Portfolio CI](https://github.com/Goktug-Dusunen/open-ai-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Goktug-Dusunen/open-ai-portfolio/actions/workflows/ci.yml)
[![Hugging Face Sync](https://github.com/Goktug-Dusunen/open-ai-portfolio/actions/workflows/sync.yml/badge.svg)](https://github.com/Goktug-Dusunen/open-ai-portfolio/actions/workflows/sync.yml)
[![Live Portfolio](https://img.shields.io/badge/live-portfolio-8df7c5)](https://goktug-dusunen.github.io/open-ai-portfolio/)
[![License: MIT](https://img.shields.io/badge/license-MIT-7aa2ff.svg)](LICENSE)

An automatically maintained index of the public models, datasets, and interactive demos published by [Göktuğ Düşünen](https://huggingface.co/GoktugD) and [Werea](https://huggingface.co/Werea-co).

This repository makes the Hugging Face portfolio discoverable from GitHub while keeping Hugging Face as the source of truth for model weights, dataset files, licenses, and model cards.

**[Explore the live portfolio →](https://goktug-dusunen.github.io/open-ai-portfolio/)**

## What is included

- Turkish NLP, retrieval, speech, OCR, document AI, and security models
- Public datasets and evaluation resources
- Hugging Face Spaces and product demos
- A machine-readable [`data/portfolio.json`](data/portfolio.json) catalog
- A responsive, searchable [GitHub Pages portfolio](https://goktug-dusunen.github.io/open-ai-portfolio/)
- A dependency-free synchronization script and scheduled GitHub Action

<!-- portfolio:start -->

## Current snapshot

Last synchronized: `2026-11-23T17:59:18+00:00`

| Publisher | Models | Datasets | Spaces | Downloads |
|---|---:|---:|---:|---:|
| [GoktugD](https://huggingface.co/GoktugD) | 30 | 20 | 9 | 2,054 |
| [Werea-co](https://huggingface.co/Werea-co) | 19 | 5 | 6 | 1,881 |

## Most-used models

| Model | Task | Downloads | Likes |
|---|---|---:|---:|
| [Werea-co/Werea-TSS](https://huggingface.co/Werea-co/Werea-TSS) | text-to-speech | 99 | 2 |
| [Werea-co/Werea-TR-TextRestore](https://huggingface.co/Werea-co/Werea-TR-TextRestore) | text-generation | 56 | 6 |
| [Werea-co/Werea-KVKK-PII-150M](https://huggingface.co/Werea-co/Werea-KVKK-PII-150M) | token-classification | 51 | 0 |
| [GoktugD/DUSUNEN-Rota-270M-v1](https://huggingface.co/GoktugD/DUSUNEN-Rota-270M-v1) | sentence-similarity | 46 | 1 |
| [Werea-co/Werea-DocOCR-1B](https://huggingface.co/Werea-co/Werea-DocOCR-1B) | image-to-text | 45 | 5 |
| [GoktugD/NanoSOC-Gemstone-2B-GGUF](https://huggingface.co/GoktugD/NanoSOC-Gemstone-2B-GGUF) | text-generation | 45 | 0 |
| [GoktugD/NanoSOC-Gemstone-4B-GGUF](https://huggingface.co/GoktugD/NanoSOC-Gemstone-4B-GGUF) | text-generation | 37 | 0 |
| [Werea-co/Werea-TR-QA](https://huggingface.co/Werea-co/Werea-TR-QA) | question-answering | 35 | 0 |
| [Werea-co/Werea-TR-NLI](https://huggingface.co/Werea-co/Werea-TR-NLI) | text-classification | 33 | 0 |
| [Werea-co/Werea-TR-QuestionType](https://huggingface.co/Werea-co/Werea-TR-QuestionType) | text-classification | 28 | 0 |

<!-- portfolio:end -->

## Update locally

```bash
python scripts/sync_huggingface.py
```

The script uses only Python's standard library. The scheduled workflow checks for public Hugging Face updates every Monday and commits only when the catalog changes.

## Quality and maintenance

- `python -m unittest discover -s tests` runs the offline test suite.
- `python scripts/validate_portfolio.py` validates catalog structure and website data parity.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) documents the contribution workflow.
- [`SECURITY.md`](SECURITY.md) explains responsible vulnerability reporting.

## License

The catalog code is available under the [MIT License](LICENSE). Models and datasets retain the licenses declared on their individual Hugging Face pages.
