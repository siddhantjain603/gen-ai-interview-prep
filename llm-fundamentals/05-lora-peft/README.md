# LoRA and parameter-efficient fine-tuning

> **Ek line me:** Poora model retrain karne ki jagah chhoti add-on layers train karo. Kam memory, chhota file.

## Definition
PEFT methods train a small number of extra parameters and keep the base weights frozen. LoRA adds a low-rank update to a weight matrix: two small matrices A (d x r) and B (r x d) are trained and their product is added to the frozen weight. QLoRA does the same on a 4-bit quantized base model.

## Hinglish me samjho
- Bade model ke weights freeze. Sirf chhote A aur B matrices train hote hain, to GPU memory kam lagti hai.
- Training ke baad adapter ek chhoti file hoti hai. Alag kaam ke liye alag adapter lagao.
- Rank r jitna bada, adapter ki capacity utni zyada par parameters bhi zyada.

## Examples

**Example 1: Parameters ka hisaab**
Ek 4096 x 4096 matrix me 16,777,216 parameters hain. Rank 8 LoRA me 2 x 4096 x 8 = 65,536 trainable parameters, yaani lagbhag 0.39%.

**Example 2: Ek base, kai adapters**
Ek hi base model pe customer support ka adapter aur code review ka adapter alag rakho aur request ke hisaab se badlo.

## Why it matters
Cheap fine-tuning is how teams adapt open models to style, format or a narrow task.

## Interview questions

**Fine-tuning vs RAG?**
Fine-tune to change behaviour, style, format or a narrow skill. Use RAG for fresh or private knowledge that changes often. Fine-tuning is a poor way to store facts.

**What is the rank in LoRA?**
The inner size r of the two small matrices. It sets how much the update can express and how many parameters you train.

## Sources
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) (opened and confirmed)
- [QLoRA](https://arxiv.org/abs/2305.14314) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../04-hallucination) | [Next](../06-rlhf-dpo)
