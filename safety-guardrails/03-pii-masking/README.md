# PII detection and masking

> **Ek line me:** Model ko bhejne se pehle naam, email, phone jaisi personal cheezein chhupa do.

## Definition
PII masking replaces personal data (emails, phone numbers, links, names) with placeholders before text is sent to a model or logged. Patterns such as emails and phone numbers suit rules and regex. Names and addresses are harder and may need NER models. Always measure recall, because a miss leaks data.

## Hinglish me samjho
- Email aur phone ke patterns fix hote hain, regex se pakad lo.
- Naam pakadna mushkil hai (har naam ka pattern nahi). Wahan NER ya position rules lagte hain.
- Logs me bhi mask karo, sirf model ko bhejte time nahi.

## Examples

**Example 1: Mask**
'Rahul Sharma, rahul@mail.com, +91 98xxxxxx10' -> '[NAME], [EMAIL], [PHONE]'.

**Example 2: Recall**
P3 ke synthetic dev set pe email, phone, link aur name masking 100% recall (offline). Naam wale part ka caveat: naam hamesha pehli line me tha, asli resumes me nahi hota.

## Why it matters
A basic privacy requirement for any HR or customer-data application.

## Interview questions

**Why measure recall rather than accuracy?**
A missed piece of PII is a leak. Over-masking is annoying, under-masking is harmful.

**Can you un-mask later?**
If you keep a secure mapping from placeholders to values you can restore them after the model call, so the model never sees the real data.

## Connection to my projects
P3 masking numbers are on synthetic resumes only, so say that.

## Sources
- [Microsoft Presidio](https://microsoft.github.io/presidio/) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-indirect-injection) | [Next](../04-jailbreaks)
