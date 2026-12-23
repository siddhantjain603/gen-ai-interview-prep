# Tokens

> **Ek line me:** Model text ko words me nahi, chhote tukdon (tokens) me padhta hai. Cost, speed aur limit sab tokens me naapi jaati hai.

## Definition
A token is a piece of text (a word, part of a word, punctuation) produced by the model's tokenizer, usually with an algorithm like BPE. The model only sees token IDs. As a rough rule, one English token is about 4 characters or 0.75 words. Hindi, code and rare words usually need more tokens per word.

## Hinglish me samjho
- Model tumhara text words me nahi padhta. Wo use chhote tukdon (tokens) me tod deta hai, jaise Lego ke blocks.
- Har token ka ek number (ID) hota hai aur model sirf numbers dekhta hai.
- Bill, speed aur limit, teeno tokens me ginte hain, words me nahi. English me lagbhag 1 word = 1.3 tokens. Hindi aur code me zyada tokens lagte hain.

## Examples

**Example 1: Word ka split**
"unbelievable" kuch tokenizers me "un" + "believ" + "able" ban sakta hai, yaani 3 tokens. Exact split tokenizer pe depend karta hai.

**Example 2: Cost nikalna (made-up prices)**
Input 1,000 tokens aur output 500 tokens. Agar price input $1 aur output $3 per million ho: 1000 x 1/1,000,000 = $0.001, 500 x 3/1,000,000 = $0.0015. Total $0.0025 per request.

## Why it matters
Everything is counted in tokens: price, context limit, and generation time. Input and output tokens are often priced differently, and output is more expensive because it is generated one token at a time.

## Interview questions

**Why tokens and not words?**
A fixed vocabulary of subwords can represent any text, including words it has never seen, without a huge vocabulary or unknown-word failures.

**Why can the same sentence cost more in Hindi than in English?**
The tokenizer was trained mostly on English text, so Hindi splits into more pieces. More tokens means more cost, more latency and less room in the context window.

**Why is output priced higher than input?**
Input tokens are processed in parallel (prefill). Output tokens are produced one after another (decode), which uses the GPU less efficiently.

## Sources
- [Hugging Face: Summary of the tokenizers](https://huggingface.co/docs/transformers/tokenizer_summary) (not re-checked)
- [Neural Machine Translation of Rare Words with Subword Units (BPE)](https://arxiv.org/abs/1508.07909) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-model-weights)
