# Model Architecture

PersonalFoundation implements an autoregressive decoder-only Transformer tailored for high-performance execution on Apple Silicon Metal GPUs.

## 1. Mathematical Specifications

### RMSNorm (Root Mean Square Normalization)
Replaces standard LayerNorm by normalizing inputs based on their root mean square value:
$$\text{RMSNorm}(x) = \frac{x}{\sqrt{\frac{1}{d}\sum_{i=1}^d x_i^2 + \epsilon}} \odot \gamma$$

### Rotary Position Embedding (RoPE)
Incorporate relative positional awareness directly into Query and Key vectors via 2D rotation matrices with base frequency $\theta = 10,000$.

### Grouped-Query Attention (GQA)
Uses 12 Query heads and 4 Key/Value heads (3:1 ratio), decreasing KV memory bandwidth while retaining multi-head representational expressiveness.

### SwiGLU MLP
$$\text{SwiGLU}(x) = (\text{Swish}(xW_{\text{gate}}) \odot xW_{\text{up}}) W_{\text{down}}$$

### True Mixed Precision
- **Master Weights**: Stored in `Float32` for optimization precision.
- **Compute**: Forward and backward computations run in hardware-accelerated `BFloat16`.
