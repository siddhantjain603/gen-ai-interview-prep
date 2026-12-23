# Golden datasets and splits

> **Ek line me:** Pehle sawal aur sahi jawab likho, dev aur test me baanto, test sirf ek baar chalao.

## Definition
A golden dataset is a set of questions with labelled expected outcomes, written before tuning. Split it into dev (for tuning) and test (run once at the end). Include hard negatives and unanswerable cases, and define matching by evidence, not by IDs that can change.

## Hinglish me samjho
- Agar test set pe baar baar tune karoge to wo test nahi rahega, dev ban jayega.
- Aasaan sawal ke saath mushkil sawal (hard negatives) aur 'jawab nahi hai' wale sawal bhi rakho.
- Jo kuch dev dekhkar badla, README me likho.

## Examples

**Example 1: Hard negative**
'Username reset' vs stored 'password reset'. Shabd milte hain par jawab alag. Easy negatives se threshold perfect dikhta hai, hard negatives se asli trade-off.

**Example 2: P2 ka split**
60 answerable (30 dev, 30 test) aur 8 unanswerable. Dev pe tune, test ek baar.

## Why it matters
Honest splits are what make reported numbers credible.

## Interview questions

**What if you tuned something after seeing dev results?**
That is fine on dev, but state it. If you change something after seeing test results, the test is spent.

**How big should the dataset be?**
Big enough that the intervals are useful. 30 questions give wide intervals, so small differences should not be claimed.

## Connection to my projects
P2 and P3 use dev/test splits; P1's threshold set is small (13 queries).

## Sources
- [BEIR benchmark](https://arxiv.org/abs/2104.08663) (not re-checked)

## My own questions
Add your questions and answers here as you meet them in interviews.

- Q: 
  A: 

---
[Previous](../02-offline-vs-online) | [Next](../04-bootstrap-confidence-intervals)
