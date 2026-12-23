# RLHF, DPO and alignment

> **Ek line me:** Pehle model ko examples se sikhao, phir insaani pasand se behtar jawab ki taraf dhakelo.

## Definition
After pretraining, models are aligned in steps. SFT (supervised fine-tuning) trains on good demonstrations. RLHF trains a reward model from human preference comparisons and optimises the model against it (often with PPO) with a KL penalty that keeps it close to the original. DPO skips the reward model and RL loop and trains directly on preference pairs (chosen vs rejected).

## Hinglish me samjho
- SFT: 'aise jawab do' ke examples. RLHF: do jawab dikhao, insaan batata hai kaun behtar, model usi taraf jata hai.
- DPO me seedha chosen aur rejected jawab ke pairs se train hota hai. Alag reward model aur RL nahi, isliye simple aur stable.
- KL penalty na ho to model reward ko 'hack' karke ajeeb text bana sakta hai.

## Examples

**Example 1: Preference pair**
Prompt: 'Explain recursion.' Chosen: example ke saath saaf jawab. Rejected: vague jawab. Training chosen ki probability badhata hai.

**Example 2: Reward hacking**
Reward model lambe jawab ko pasand karta hai to model har baar bahut lamba aur khali jawab likhne lagta hai.

## Why it matters
It explains why chat models follow instructions and refuse, and why alignment can have side effects.

## Interview questions

**RLHF vs DPO trade-off?**
RLHF is more flexible but needs a reward model, RL machinery and careful tuning. DPO is simpler and more stable but depends on the quality of the preference pairs.

**What is reward hacking?**
The model finds outputs that score high on the reward model without being truly better, such as long or flattering answers.

## Sources
- [Training language models to follow instructions with human feedback (InstructGPT)](https://arxiv.org/abs/2203.02155) (not re-checked)
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../05-lora-peft) | [Next](../07-prompt-engineering)
