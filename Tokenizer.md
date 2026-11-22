# BPE Tokenizer

PersonalFoundation features a native Byte-Pair Encoding (BPE) tokenizer implemented in Swift with zero external C++ library dependencies.

## Key Properties
- **Base Units**: UTF-8 bytes (`0...255`).
- **Vocabulary Size**: 32,000 tokens for the 110M model.
- **Special Tokens**:
  - `<|im_start|>` (ID: 0)
  - `<|im_end|>` (ID: 1)
  - `<|user|>` (ID: 2)
  - `<|assistant|>` (ID: 3)
- **Serialization**: Supports JSON and `.pftok` binary formats for instant loading.
