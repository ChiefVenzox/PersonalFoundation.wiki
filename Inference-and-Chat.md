# Inference and Chat

PersonalFoundation provides interactive text generation and conversational inference through the `PersonalFoundationChat` target.

## Sampling Strategies
- **Temperature**: Controls randomness ($T \to 0$ for greedy, $T \approx 0.7$ for creative).
- **Top-p (Nucleus) Sampling**: Restricts probability distribution to the top cumulative probability mass.
- **KV Cache**: Accelerates generation from $O(N^2)$ to $O(N)$ operations during token rollout.
