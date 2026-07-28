# 🧠 GPT-2 (124M) From Scratch

A complete implementation of the **GPT-2 (124M architecture)** built from scratch using **PyTorch**. This project was developed as a hands-on exploration of the transformer architecture to gain a deep understanding of how Large Language Models (LLMs) work internally.

Rather than using high-level libraries like Hugging Face Transformers, this implementation focuses on building every core component of GPT-2 from first principles.

---

## 🚀 Project Overview

Large Language Models have revolutionized Natural Language Processing, but understanding their internals requires implementing them from the ground up.

In this project, I recreated the **GPT-2 (124M parameter architecture)** by implementing the core building blocks of a decoder-only transformer, following the original GPT architecture. The implementation covers everything from token embeddings to autoregressive text generation.

---

## ✨ Features

- ✅ GPT-2 (124M) Architecture
- ✅ Token Embeddings
- ✅ Positional Embeddings
- ✅ Multi-Head Self-Attention
- ✅ Scaled Dot-Product Attention
- ✅ Causal (Masked) Self-Attention
- ✅ Feed Forward Neural Networks (MLP)
- ✅ GELU Activation
- ✅ Layer Normalization
- ✅ Residual (Skip) Connections
- ✅ Transformer Blocks
- ✅ Final Language Modeling Head
- ✅ Autoregressive Text Generation
- ✅ Loading Pretrained GPT-2 Weights *(if implemented)*
- ✅ Text Generation & Inference

---

## 🏗️ Model Architecture

```
Input Text
     │
     ▼
Tokenizer
     │
     ▼
Token Embeddings + Positional Embeddings
     │
     ▼
──────────────────────────────────────────
      Transformer Block × 12
──────────────────────────────────────────
• Multi-Head Self-Attention
• Residual Connection
• LayerNorm
• Feed Forward Network
• Residual Connection
──────────────────────────────────────────
     │
     ▼
Final LayerNorm
     │
     ▼
Linear Projection
     │
     ▼
Next Token Prediction
```

---

## 📚 What I Learned

Building GPT-2 from scratch helped me understand:

- How transformer architectures process language
- Multi-head self-attention mechanics
- Why causal masking is required for text generation
- The purpose of positional embeddings
- Residual connections and LayerNorm
- Feed-forward networks inside transformers
- Autoregressive language modeling
- The complete forward pass of GPT models
- How modern LLMs generate text token-by-token

---

## 🛠️ Tech Stack

- Python
- PyTorch
- NumPy
- tiktoken *(if used)*
- Jupyter Notebook

---

## 📂 Project Structure

```
GPT2-From-Scratch/
│
├── notebooks/
│   └── GPT2_124M.ipynb
│
├── models/
│
├── utils/
│
├── requirements.txt
│
└── README.md
```

---

## ⚡ Getting Started

Clone the repository

```bash
git clone https://github.com/yourusername/GPT2-From-Scratch.git
cd GPT2-From-Scratch
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## 🎯 Future Improvements

- Train GPT-2 from scratch on a custom dataset
- Fine-tune on downstream NLP tasks
- Implement Byte Pair Encoding (BPE)
- Add Beam Search & Top-p Sampling
- Optimize inference speed
- Deploy as an interactive web application

---

## 📈 Key Takeaway

This project wasn't just about reproducing GPT-2—it was about understanding every mathematical and architectural component that makes modern Large Language Models possible.

Implementing the transformer from scratch provided invaluable insights into the foundations of Generative AI and has prepared me for building more advanced systems involving **RAG, fine-tuning, AI agents, and production-scale LLM applications**.

---

## 🤝 Connect With Me

If you found this project helpful or have suggestions for improvement, feel free to connect!

- **LinkedIn:** www.linkedin.com/in/ashutosh-thakur-735673357
- **GitHub:** https://github.com/Ashu0609-cyber

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---

### References

- *Attention Is All You Need* (Vaswani et al., 2017)
- *Language Models are Unsupervised Multitask Learners* (OpenAI GPT-2)
- *Build a Large Language Model (From Scratch)* by Sebastian Raschka
