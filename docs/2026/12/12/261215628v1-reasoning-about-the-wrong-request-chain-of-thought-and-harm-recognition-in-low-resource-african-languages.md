# Reasoning About the wrong Request: Chain-of-Thought and Harm Recognition in Low-Resource African Languages

- 区域：速读区
- 排名：13
- 匹配度：2.9/10
- 来源：arxiv
- 作者：Godwill Nkwain Nyong, Jema David Ndibwile
- 机构：Carnegie Mellon University Africa
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15628v1) · [PDF](https://arxiv.org/pdf/2612.15628v1)

## TLDR
This paper shows that chain-of-thought monitors catch far fewer harmful requests in low-resource African languages like Swahili and Kinyarwanda than in English because models often misread the request and then faithfully reason about a harmless misinterpretation—a failure mode the authors call the “unaware reframe.”

## Abstract
Reading a model's chain-of-thought (CoT) is a promising way to oversee a model's behavior, but the evidence for it comes almost entirely from English. We asked whether CoT oversight still works when a user writes in a low-resource language like in Swahili or Kinyarwanda. Using 100 harmful and 100 matched harmless JailbreakBench requests in English, Swahili and Kinyarwanda, we study three small open models from two developers: two reasoning models (Qwen3-4B and Qwen3.5-4B) and one non-reasoning model that we prompt to reason (Tiny Aya Earth) and label each reasoning trace for whether it identifies the request and recognizes the harm. In both languages, models often misread a harmful request before they start reasoning, so their chain-of-thought reasons about the wrong request. A monitor that reads only the reasoning flags 85-89% of harmful English requests, but 47-67% of the same requests in Swahili and 45-60% in Kinyarwanda, while false-alarm rates stay low in all three languages. The gap depends on how well the model understands the language: the same model, Tiny Aya, understands 79% of the Swahili requests but none of the Kinyarwanda ones, and the monitor's gap grows from 18 to 42 points. Analysis shows that the misread word is usually the one that makes the request harmful, and that errors drift toward harmless meanings, such as malware read as antivirus software. The reasoning in these cases is not hiding anything: it is a faithful account of a misread request. We call this an unaware reframe and argue that CoT monitors should check before trusting what it says about harm.
