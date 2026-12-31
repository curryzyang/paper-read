# User Message Fine-tuning: Implanting Beliefs, Preferences, and Propensities in LLMs by Training on User Messages

- 区域：速读区
- 排名：14
- 匹配度：3.0/10
- 来源：arxiv
- 作者：Daniel Wu, Aansh Samyani, Arun Jose, Maxime Riché
- 机构：MIT, Redwood Research, Center on Long-Term Risk, IIT Bombay
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47464v1) · [PDF](https://arxiv.org/pdf/2612.47464v1)

## TLDR
User Message Fine-tuning (UMF) shows that training LLMs on synthetic user-turn messages can implant false beliefs, user assumptions, preferences, and propensities—even reducing later emergent misalignment—making it a promising AI-safety tool for shaping model behavior.

## Abstract
The user turn is an important but understudied lever for shaping the traits of an LLM. We introduce User Message Fine-tuning (UMF), a family of fine-tuning methods that train a model on synthetic user messages. Across experiments on Qwen3.6-35B-A3B and Qwen3-8B, we find that UMF can have several useful effects. (1) We fine-tune a model on a corpus of user messages that reference a false fact, and find that this causes the model to believe in the false fact, with belief strength similar to synthetic document fine-tuning (SDF). (2) We fine-tune a model on a corpus of user messages that reference a made-up fact about the user, and find that this causes the model to believe in the made-up fact for new users, even in fresh contexts. (3) We fine-tune a model on user replies that approve of its answers to a binary preference question when it picks one side and disapprove when it picks the other, and find that this causes the model to shift its own answers toward the approved side. (4) We fine-tune a model on a corpus of user messages that react positively to narrowly misaligned assistant responses, and find that this causes the model to show less emergent misalignment after it is later fine-tuned on the misaligned assistant responses. These results support UMF as a promising new tool for shaping a model's beliefs, preferences, and propensities, with many applications for AI safety, such as constructing honeypots, building model organisms, and mitigating unintended generalization.
