# Transformer and attention

> **Ek line me:** Attention me har token dekhta hai ki baaki tokens me se kaun uske liye zaroori hain.

## Definition
A transformer stacks layers of self-attention and feed-forward blocks. In self-attention each token gets a query, key and value vector. Attention weights come from softmax(Q.K / sqrt(d)) and are used to mix the value vectors. Decoder-only models (GPT-style) use a causal mask, so a token sees only earlier tokens.

## Hinglish me samjho
- Attention = har shabd poochta hai: 'mere matlab ke liye baaki shabdon me se kaun important hai?' Jitna zyada match, utna zyada weight.
- Causal mask ka matlab: shabd sirf pichhle shabd dekh sakta hai, aage ke nahi. Warna training me answer dekh leta.
- Sabhi tokens ek dusre ko dekhte hain, isliye length double karo to attention ka kaam lagbhag 4 guna.

## Examples

**Example 1: Pronoun**
'The trophy did not fit in the suitcase because it was too big.' Yahan 'it' ke liye attention 'trophy' pe zyada jata hai, 'suitcase' pe kam.

**Example 2: Length ka kharcha**
Prompt 2,000 se 4,000 tokens hua (2x). Prefill me attention ka compute lagbhag 4x hota hai, isliye lamba context mehnga padta hai.

## Why it matters
It explains why long context is expensive, why the KV cache exists, and why decoder-only models generate left to right.

## Interview questions

**Why divide by sqrt(d)?**
Dot products grow with the vector dimension. Without scaling, softmax saturates and gradients become tiny.

**Encoder vs decoder models?**
Encoders (BERT) see the whole sequence in both directions and suit embeddings and classification. Decoder-only models use a causal mask and generate text.

## Sources
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-embeddings)
