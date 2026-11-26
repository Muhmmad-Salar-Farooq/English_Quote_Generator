# AI-Powered English Quote Generator

**Transforming ideas into words with Generative AI.**

## Overview

The AI-Powered English Quote Generator is a Natural Language Processing (NLP) project built on OpenAI's GPT-1 architecture. It fine-tunes a pre-trained language model on an English quotes dataset to generate creative, topic-specific quotes.

The system takes a topic as input and generates multiple unique quote variations using autoregressive text generation and controlled sampling techniques.

## Key Features

- **Topic-Based Generation:** Generate quotes around themes such as Love, Life, and Inspiration.
- **GPT-1 Fine-Tuning:** Adapt a pre-trained GPT-1 model to a specialized text-generation task.
- **Controlled Creativity:** Use Temperature, Top-K, and Top-P sampling to control output diversity.
- **Custom Tokenization:** Introduce special tokens to structure topic-based input and quote generation.
- **Model Evaluation:** Measure performance using validation loss and perplexity.
- **Model Export:** Save the fine-tuned model and tokenizer for future use.

## Technology Stack

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- OpenAI GPT-1
- NLP and Generative AI

## Dataset

The project uses the [English Quotes Dataset](https://huggingface.co/datasets/Abirate/english_quotes) from Hugging Face.

The dataset is filtered, formatted, and divided into training and validation sets to prepare it for model fine-tuning.

## Model Architecture & Training

Rather than training a language model from scratch, this project fine-tunes a pre-trained GPT-1 model for specialized quote generation.

**Training Configuration:**
- Model: OpenAI GPT-1
- Training Epochs: 5
- Training Batch Size: 16
- Maximum Token Length: 96
- Learning Rate: 6.25e-5
- Validation Split: 10%
- Learning Rate Scheduler: Cosine

## How It Works

1. **Data Preparation:** Clean and filter the English quotes dataset.
2. **Text Formatting:** Organize quotes with topic labels and special tokens.
3. **Tokenization:** Convert text into model-readable tokens.
4. **Fine-Tuning:** Train GPT-1 on the prepared dataset.
5. **Evaluation:** Evaluate the model using validation loss and perplexity.
6. **Generation:** Generate topic-specific quotes using controlled sampling.
7. **Export:** Save the trained model and tokenizer.

## Example Usage

```python
generate_quote("love")
generate_quote("life", temperature=0.7)
generate_quote("inspirational")
```

The model generates multiple quote variations based on the selected topic.

## Installation

Install the required dependencies:

```bash
pip install transformers datasets accelerate torch
```

## Project Output

The final fine-tuned model and tokenizer are saved in:

```text
gpt1-quotes-final/
```

The project also exports the model as a ZIP archive for convenient storage and reuse.

## Project Objective

The objective is to demonstrate practical implementation of Generative AI, transfer learning, language-model fine-tuning, and autoregressive text generation through a focused NLP application.

---

**Built with Python, PyTorch, and Hugging Face Transformers.**

*Engineering intelligent language-generation systems, one model at a time.*
