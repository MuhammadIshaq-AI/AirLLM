# AirLLM
This repository demonstrates how to run large language models efficiently using AirLLM on Google Colab with minimal GPU memory.

AirLLM on Google Colab

Run large language models efficiently on low-memory GPUs using AirLLM inside Google Colab.

This project demonstrates how to load and generate text from models like Platypus2-7B without needing high-end hardware.

✨ Features
⚡ Run LLMs with minimal GPU memory
📦 Simple setup with pip install
🤖 Hugging Face model support
☁️ Optimized for Google Colab
🔁 Streaming weights instead of full model loading

📌 Installation
pip install -U airllm

🖥️ Run on Google Colab

Open Google Colab
Enable GPU:
Runtime → Change runtime type → GPU
Install dependencies:


How It Works

AirLLM reduces memory usage by:

Loading model weights on demand
Streaming layers instead of keeping everything in VRAM
Making large models runnable on limited GPUs like Colab

📦 Supported Models
Platypus2-7B
LLaMA-based models
Other Hugging Face compatible models

⚠️ Notes
GPU is required for best performance
Colab free tier may have limitations
First run may take time due to model download
