# PersonalFoundation Documentation

Welcome to the **PersonalFoundation** Wiki! 

PersonalFoundation is a modern from-scratch Foundation Model architecture written in **Swift 6** using **mlx-swift** for Apple Silicon hardware (M1/M2/M3/M4/M5 series with Unified Memory).

---

## 📚 Table of Contents

- [[Architecture|Architecture]]: Mathematical specifications of the decoder-only Transformer layers (RMSNorm, RoPE, GQA, SwiGLU, KV Cache).
- [[Tokenizer|Tokenizer]]: Byte-Pair Encoding (BPE) implementation, special token handling, and vocabularies.
- [[Training-and-Fine-Tuning|Training and Fine Tuning]]: Pre-training loop, Masked Supervised Fine-Tuning (SFT), gradient accumulation, and learning rate scheduling.
- [[Inference-and-Chat|Inference and Chat]]: Auto-regressive generation, KV cache accelerated token generation, and interactive chat.

---

## ⚡ Quick Start

```bash
# Clone the repository
git clone https://github.com/ChiefVenzox/PersonalFoundation.git
cd PersonalFoundation

# Build the project
swift build

# Run SFT Chat Training
swift run -c release PersonalFoundationTrain

# Run Interactive Terminal Chat
swift run -c release PersonalFoundationChat
```
