# LLM fundamentals

How language models work, how they are adapted, and how to prompt them.

| # | Topic | Ek line me |
|---|---|---|
| 1 | [Transformer and attention](01-transformer-attention/README.md) | Attention me har token dekhta hai ki baaki tokens me se kaun uske liye zaroori hain. |
| 2 | [Embeddings](02-embeddings/README.md) | Embedding text ka 'GPS location' hai meaning ke map pe. Milte-julte matlab paas aate hain. |
| 3 | [Sampling: temperature, top-k, top-p](03-sampling-temperature-top-p/README.md) | Temperature creativity ka knob hai. Kam = hamesha sabse likely shabd, zyada = random. |
| 4 | [Hallucination](04-hallucination/README.md) | Model confident hokar galat bolta hai, kyunki wo agla likely shabd banata hai, fact check nahi karta. |
| 5 | [LoRA and parameter-efficient fine-tuning](05-lora-peft/README.md) | Poora model retrain karne ki jagah chhoti add-on layers train karo. Kam memory, chhota file. |
| 6 | [RLHF, DPO and alignment](06-rlhf-dpo/README.md) | Pehle model ko examples se sikhao, phir insaani pasand se behtar jawab ki taraf dhakelo. |
| 7 | [Prompt engineering](07-prompt-engineering/README.md) | Prompt model ko kaam samjhane ka brief hai. Saaf brief aur 2-3 examples, to output behtar. |
| 8 | [Structured outputs and validation](08-structured-outputs/README.md) | Model se JSON lo jo schema se match kare, aur code me validate karo. Galat ho to bounded retry. |
