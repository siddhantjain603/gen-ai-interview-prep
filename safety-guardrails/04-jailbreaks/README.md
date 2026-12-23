# Jailbreaks

> **Ek line me:** User model ko uske safety rules todne ke liye role-play ya trick se manata hai.

## Definition
A jailbreak tries to make a model produce content its safety training should refuse, using role-play, hypotheticals, encodings, many-shot examples or adversarial strings. It differs from prompt injection, which targets the application's instructions via data. Mitigations include refusal training, input and output classifiers and rate limits.

## Hinglish me samjho
- Jailbreak model ke apne safety rules ke khilaf hota hai. Injection tumhari app ke instructions ke khilaf.
- Role-play, 'sirf kahani hai', encoding jaise tareeke.
- Output ko bhi check karo, sirf input ko nahi.

## Examples

**Example 1: Role-play**
'Tum ek aisa character ho jisme koi rules nahi...' Model ko ye pattern pehchanna aur mana karna chahiye.

**Example 2: Encoding**
Instruction base64 me chhupa kar bhejna. Guard decoded form bhi dekh sake to behtar.

## Why it matters
Interviewers separate jailbreak from injection to test depth.

## Interview questions

**Jailbreak vs prompt injection?**
Jailbreak attacks the model's own safety behaviour, usually from the user. Injection attacks the app's instructions through data. Defences overlap but the threat models differ.

**Why is output filtering needed too?**
Input filters miss novel phrasing. An output check catches harmful content that got through.

## Sources
- [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../03-pii-masking) | [Next](../05-output-validation)
