# ChartVision

**Automated Chart-to-CSV Extraction Pipeline for Finance & Consulting**

## Overview

ChartVision is an end-to-end machine learning pipeline that converts PDF-embedded charts (bar, line, pie, waterfall) into clean, structured CSV files. Designed for M&A transaction advisory workflows, the system enables analysts to extract data from pitchbooks and investor presentations in seconds instead of hours.

The project benchmarks three categories of approaches across the **Traditional OCR → Vision-Language Model (VLM) → Multimodal LLM (MLLM)** spectrum to determine the optimal solution for automated chart digitization.

## Key Results

| Model | Type | TableRA | Score |
|-------|------|---------|-------|
| B0 | Traditional OCR (Tesseract + OpenCV) | 0% | 17% |
| B1 | VLM Zero-shot (DePlot) | 6% | 38% |
| B2 | MLLM Zero-shot (GPT-4o) | 55% | 66% |
| P1 | VLM Fine-tuned (DePlot + LoRA) | 5% | 37% |
| **P2** | **MLLM + RAG (GPT-5.1 + ChromaDB)** | **85%** | **88%** |

**Best Performance:** GPT-5.1 with Retrieval-Augmented Generation achieves **88% composite accuracy** and **85% numeric extraction accuracy**, significantly outperforming all baselines.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ChartVision Pipeline                      │
├─────────────────────────────────────────────────────────────┤
│  Input          Model Selection                              │
│  Chart    ─►   ┌─────────┬─────────┬─────────┐              │
│  Image         │   B0    │  B1/P1  │  B2/P2  │              │
│                │ OCR+CV  │ DePlot  │   GPT   │              │
│                │         │ ±LoRA   │  +RAG   │              │
│                └────┬────┴────┬────┴────┬────┘              │
│                     │         │         │                    │
│                     └────────►▼◄────────┘                    │
│                         Router (Selector)                    │
│                    Confidence-based model selection          │
│                              │                               │
│                              ▼                               │
│                    Structured CSV Output                     │
│              Title | Unit | Table | Note | Source            │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Multi-Model Pipeline**: Supports Traditional OCR, Vision-Language Models, and Multimodal LLMs
- **LoRA Fine-tuning**: Parameter-efficient adaptation of DePlot for finance domain
- **RAG Integration**: ChromaDB-based retrieval for finance KPI context enhancement
- **Confidence-based Router**: Automatically selects optimal model output
- **Interactive Demo**: Gradio web interface for real-time chart extraction
- **Comprehensive Evaluation**: 7-metric framework measuring structural and numeric accuracy

## Technology Stack

| Category | Technologies |
|----------|--------------|
| Deep Learning | PyTorch, CUDA, HuggingFace Transformers |
| Fine-tuning | PEFT (LoRA) |
| MLLM | OpenAI API (GPT-4o, GPT-5.1) |
| RAG | LangChain, ChromaDB |
| Traditional CV | OpenCV, Tesseract OCR |
| Demo | Gradio |

## Key Findings

1. **RAG outperforms Fine-tuning for Limited Data**
   - RAG: +30% TableRA improvement
   - LoRA Fine-tuning: -1% (insufficient training data)

2. **Clear Performance Hierarchy**
   ```
   MLLM+RAG (88%) > MLLM (66%) >> VLM (38%) > OCR (17%)
   ```

3. **Complementary Model Strengths**
   - VLM excels at structure (100% Unit accuracy, 100% CSV validity)
   - MLLM excels at numeric extraction (85% TableRA) and classification (100% chart type accuracy)

## Dataset

- **80 annotated finance charts** from investor presentations, earnings reports, and pitch decks
- **4 chart types**: Bar, Line, Pie, Waterfall
- **Train/Val/Test split**: 40 / 8 / 32

## Full Code Access

The complete source code, trained models, and dataset are available in a private repository.

**To request access:** Please refer to the GitFront link provided in my resume, or contact me directly.

## Contact

**Tzu-Chieh Lin**
University of Pennsylvania
M.S.E. in Data Science
tzuchieh@seas.upenn.edu

---

*Developed for CIS 5810: Computer Vision and Computational Photography*
*University of Pennsylvania, Fall 2025*
