# Training and Fine-Tuning

The training infrastructure in PersonalFoundation handles both large-scale unsupervised pre-training and instruction-following Supervised Fine-Tuning (SFT).

## Features
- **Gradient Accumulation**: Enables training with effective batch sizes exceeding physical VRAM limits.
- **Gradient Clipping**: Prevents exploding gradients with max L2-norm thresholding.
- **Cosine Annealing with Linear Warmup**: Smooth learning rate schedules via `LRScheduler`.
- **Masked SFT Loss**: Uses `-100` target mask so only assistant responses contribute to cross-entropy loss.
- **Safetensors Checkpointing**: Periodic serialization via `CheckpointManager`.
