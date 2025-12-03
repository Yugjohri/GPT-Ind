# GPT from Scratch with PyTorch

This repository contains an implementation of a **Generative Pre-trained Transformer (GPT)** Large Language Model, built from scratch using **Python** and **PyTorch**. 

Based on the architecture described in the paper *"Attention Is All You Need"* by googlee and the GPT series, this project demonstrates the inner workings of modern LLMs, including the self-attention mechanism, transformer blocks, and efficient training techniques.

## 🚀 Features

* **Transformer Architecture:** Full implementation of a decoder-only Transformer, the architecture behind GPT-2 and GPT-3.
* **Self-Attention Mechanism:** Includes Scaled Dot-Product Attention and Multi-Head Attention blocks.
* **Training Pipeline:** Custom training loop with batching, loss estimation, and the AdamW optimizer.
* **GPU Acceleration:** Fully supports CUDA for accelerated training on NVIDIA GPUs.
* **Tokenization:** Character-level tokenizer (can be extended to sub-word tokenizers like BPE).
* **Data Handling:** Scripts to process and train on large datasets like **OpenWebText** (Reddit data) or smaller texts like *The Wizard of Oz*.
* **Generation/Chat:** A script to interact with the trained model and generate text.

## 🛠️ Tech Stack

* **Language:** Python 3.x
* **Deep Learning Framework:** PyTorch
* **Libraries:** `numpy`, `mmap`, `pickle` (standard libs)

## 📂 Project Structure

* `training.py`: The main script for defining the model architecture and running the training loop.
* `chatbot.py`: A script to load a saved model and interact with it (text generation).
* `data_extract.py`: (Optional) Utilities for downloading and processing the OpenWebText dataset.
* `model-01.pkl`: (Generated) The file where model weights are saved after training.
