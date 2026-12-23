# Sampling: temperature, top-k, top-p

> **Ek line me:** Temperature creativity ka knob hai. Kam = hamesha sabse likely shabd, zyada = random.

## Definition
At each step the model gives probabilities for the next token. Temperature rescales the logits before softmax: low values make the choice more deterministic, high values more random. Top-k keeps the k most likely tokens. Top-p (nucleus) keeps the smallest set of tokens whose probabilities add up to at least p. Greedy decoding always takes the most likely token.

## Hinglish me samjho
- Temperature 0 ke paas: model almost hamesha top token chunta hai. Facts aur JSON ke liye accha.
- Temperature zyada: jawab alag alag aate hain. Brainstorming ke liye accha.
- top-p: sirf wahi tokens lo jinki probability milke p% ho jaye, baaki chhod do.

## Examples

**Example 1: Top-p ka hisaab**
Next token: Paris 0.7, Lyon 0.2, Rome 0.1. top-p 0.8 me Paris akela 0.7 hai (kam), Paris + Lyon = 0.9 (kaafi). To Paris aur Lyon me se chunega, Rome nahi.

**Example 2: Kaam ke hisaab se**
Extraction, classification, RAG answers: temperature 0 ya bahut kam. Naam ya idea brainstorming: 0.8 se 1.0.

## Why it matters
Wrong sampling settings cause either unstable structured outputs or dull repeated text.

## Interview questions

**Is temperature 0 fully deterministic?**
Not always. GPU floating-point behaviour, batching and provider changes can still make outputs differ slightly, although they are very stable.

**Which settings for RAG answers?**
Low temperature, so the model sticks to the sources instead of inventing details.

## Sources
- [The Curious Case of Neural Text Degeneration (nucleus sampling)](https://arxiv.org/abs/1904.09751) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-embeddings) | [Next](../04-hallucination)
