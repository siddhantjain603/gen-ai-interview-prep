# Cheat sheet: Evaluation

One page for last-minute revision. Details are in [`evaluation/`](../evaluation/README.md).

| Topic | Ek line me | Say this (definition) | Be ready for |
|---|---|---|---|
| [LLM-as-judge](../evaluation/01-llm-as-judge/README.md) | Ek LLM doosre LLM ke jawab ko score karta hai. Tez aur sasta, par biases hote hain. | An LLM judge scores outputs against a rubric or reference, such as faithfulness or correctness. | How do you validate a judge? |
| [Offline vs online evaluation](../evaluation/02-offline-vs-online/README.md) | Offline: release se pehle fixed dataset pe. Online: asli users ke saath release ke baad. | Offline evaluation runs the system on a fixed labelled dataset before release and gives repeatable numbers. | Why can offline and online results disagree? |
| [Golden datasets and splits](../evaluation/03-golden-datasets/README.md) | Pehle sawal aur sahi jawab likho, dev aur test me baanto, test sirf ek baar chalao. | A golden dataset is a set of questions with labelled expected outcomes, written before tuning. | What if you tuned something after seeing dev results? |
| [Confidence intervals and bootstrap](../evaluation/04-bootstrap-confidence-intervals/README.md) | Chhote dataset pe ek number kaafi nahi. Uske saath ek range batao jisme asli value hone ki sambhavna ho. | A confidence interval shows the uncertainty of a metric from a finite sample. | Why not just report the average? |
| [Regression testing for prompts and models](../evaluation/05-regression-testing/README.md) | Har change pe eval chalao, taaki ek cheez sudharte hue doosri na bigde. | Regression testing re-runs a fixed evaluation set after every prompt, model, retrieval or code change, compares against a baseline and blocks the change if a metric drops below a threshold. | Why not run the full eval on every commit? |
| [A/B tests and online metrics](../evaluation/06-ab-testing/README.md) | Do versions ko asli users ke alag alag hisson pe chalao aur dekho kaun behtar hai. | An A/B test splits live traffic between a control and a variant and compares pre-chosen metrics with enough samples. | What can go wrong with LLM A/B tests? |
