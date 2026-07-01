# Hugging Face Demo

This folder contains a small Hugging Face demo that uses the `transformers` pipeline to run an image-text-to-text model.

## Overview

- `main.py`: loads the `google/gemma-4-31B-it` model using a Hugging Face pipeline and sends an image plus a text question to it.
- `requirement.txt`: dependencies for the demo.

## What it does

The script sends one message containing:
- an image URL
- a text prompt asking about the image

The model generates a text response based on the image and question.

## Requirements

- Python 3.11+ recommended
- `transformers`
- `huggingface_hub`

## Setup

1. Create a virtual environment:

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```bash
pip install -r requirement.txt
pip install transformers
```

## Usage

Run the demo:

```bash
python main.py
```

## Notes

- The demo uses `google/gemma-4-31B-it`, an image-capable text generation model.
- If running locally, ensure you have internet access for the model and image URL.
- You can replace the sample image URL and prompt in `main.py` to explore other image-question combinations.
