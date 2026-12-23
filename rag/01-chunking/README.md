# Chunking

> **Ek line me:** Document ko chhote tukdon me todna taaki search sahi hisse tak pahunche.

## Definition
Chunking splits documents into pieces for indexing. Size, overlap and boundaries matter: small chunks match precisely but lose context, large chunks keep context but dilute the match. Structure-aware chunking follows headings or paragraphs.

## Hinglish me samjho
- Bahut chhota chunk: match accha par context gayab. Bahut bada: context hai par match dhundhla.
- Overlap isliye ki baat do chunks ke beech na kat jaye.
- Size ka fayda eval se pata chalta hai, andaze se nahi.

## Examples

**Example 1: Size ka asar**
50 token ka chunk 'refund within 7 days' ka sirf aadha hissa pakad sakta hai. 2,000 token ka chunk ek hi baat ke saath 10 alag baatein le aata hai.

**Example 2: Overlap**
200 token chunks aur 40 token overlap: chunk 1 token 1 se 200, chunk 2 token 161 se 360. Beech ki line dono me rehti hai.

## Why it matters
Chunking quality sets a ceiling on retrieval quality.

## Interview questions

**How do you choose chunk size?**
Try a few sizes on a labelled question set and compare recall and answer quality. Start near 200 to 500 tokens, then tune.

**Fixed-size vs semantic chunking?**
Fixed-size is simple and predictable. Structure or semantic chunking respects headings and topics and usually keeps passages more coherent, but is more work.

## Connection to my projects
P2 uses heading-aware chunks of about 200 tokens with 40 overlap.

## Sources
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Next](../02-hybrid-search)
