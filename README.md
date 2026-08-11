# Pangazou.AI

## Inspiration

Named after the spirit of Sabah's legendary warriors — **Monsopiad**, **Antanom**, **Mat Salleh**, and **Si Gunting** — who defended their land and people. Pangazou.AI carries that same spirit forward: defending and preserving Sabah's identity in the age of AI.

## What is Pangazou.AI

A fully conversational AI built to speak in authentic **Sabah dialects and slang** — not just standard Malay or English, but the way Sabahans actually talk.

## Why

Younger Sabahans are increasingly disconnected from their native dialects and local slang, and most AI assistants only understand standard Malay/English — leaving no space for how Sabah actually speaks. Pangazou.AI closes that gap conversationally, making it natural and engaging to learn Sabah's language and culture through everyday conversation.

## Goals

- Be fully conversational in Sabah dialects and slang
- Teach and preserve Sabahan culture and history — including figures like Monsopiad, Antanom, Mat Salleh, and Si Gunting — through interactive conversation
- Make learning Sabah's language and culture accessible and engaging for the younger generation

## Tech Stack

**Core (decided):**
- Python
- PyTorch — primary deep learning framework for model architecture and training
- Keras — rapid prototyping and experimentation
- React.js — frontend conversational interface

**Planned / under evaluation:**
- Tokenizer: SentencePiece or Hugging Face `tokenizers`, trained on a custom Sabah-dialect corpus
- Data processing: Pandas, NumPy
- Training infra: CUDA, PyTorch Lightning (for scaling training loops)
- Serving/API: FastAPI — bridges the React frontend and the PyTorch/Keras model backend

## Status

In development.

## Author

Cedric Evan Cyril Gerald
