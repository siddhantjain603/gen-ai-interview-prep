# Tokens

> **Simple me:** Model text ko words me nahi, chhote tukdon (tokens) me padhta hai. Cost, speed aur limit sab tokens me naapi jaati hai.

## What it is
A token is a piece of text (a word, part of a word, punctuation) produced by the model's tokenizer, usually with an algorithm like BPE. The model only sees token IDs. As a rough rule, one English token is about 4 characters or 0.75 words. Hindi, code and rare words usually need more tokens per word.

## Why it matters
Everything is counted in tokens: price, context limit, and generation time. Input and output tokens are often priced differently, and output is more expensive because it is generated one token at a time.

## Interview questions

**Why tokens and not words?**
A fixed vocabulary of subwords can represent any text, including words it has never seen, without a huge vocabulary or unknown-word failures.

**Why can the same sentence cost more in Hindi than in English?**
The tokenizer was trained mostly on English text, so Hindi splits into more pieces. More tokens means more cost, more latency and less room in the context window.

**Why is output priced higher than input?**
Input tokens are processed in parallel (prefill). Output tokens are produced one after another (decode), which uses the GPU less efficiently.

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
 [Next](../02-model-weights)
