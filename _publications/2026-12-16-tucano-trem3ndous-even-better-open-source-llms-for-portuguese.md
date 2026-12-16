---
title: "Tucano Trem3ndous: Even Better Open Source LLMs for Portuguese"
collection: publications
category: manuscripts
permalink: /publication/2026-12-16-tucano-trem3ndous-even-better-open-source-llms-for-portuguese
excerpt: 'Tucano 3 is the third generation of our open-source LLMs for Portuguese: twelve models in four sizes (0.5B to 35B-A3B), in Base, Instruct, and Think variants, released together with the datasets, code, training logs, and evaluations that produced them.'
date: 2026-12-16
venue: 'Hugging Face Blog'
paperurl: 'https://huggingface.co/blog/Polygl0t/tucano3'
---

Nicholas Kluge Corrêa, Anna Höpfner, and Aniket Sen

**Summary**

Tucano 3 continues the line of work that began with TeenyTinyLlama (2024), Tucano (2025), and Tucano 2 Cool (2026). Each model starts from a multilingual Qwen checkpoint, receives a Portuguese tokenizer through a new transplantation method (ResOMP), and is then continually pretrained and post-trained on Portuguese data, including the new GigaVerbo-v3 Synth, SFT, and Preferences datasets. Context windows grow from 4K tokens in Tucano 2 to 32K (0.5B, 1.5B, 4B) and 131K (35B-A3B), and the Think variants reason natively in Portuguese. In our evaluations, Tucano3-35B-A3B is the highest-scoring Portuguese-adapted model we have run, every Base model ranks first in its size class, and Tucano 3 improves on Tucano 2 at every size. The post also documents where the models fall short, including the gap that remains to the Qwen3.6-35B-A3B starting point.

**Resources**

- Blog post: [Tucano Trem3ndous: Even Better Open Source LLMs for Portuguese](https://huggingface.co/blog/Polygl0t/tucano3)
- Models: [Base](https://huggingface.co/collections/Polygl0t/tucano-3-base), [Instruct](https://huggingface.co/collections/Polygl0t/tucano-3-instruct), and [Think](https://huggingface.co/collections/Polygl0t/tucano-3-think)
- Datasets: [GigaVerbo-v3 Synth](https://huggingface.co/datasets/Polygl0t/gigaverbo-v3-synth), [GigaVerbo-v3 SFT](https://huggingface.co/datasets/Polygl0t/gigaverbo-v3-sft), and [GigaVerbo-v3 Preferences](https://huggingface.co/datasets/Polygl0t/gigaverbo-v3-preferences)
- Code: [llm-foundry](https://github.com/Polygl0t/llm-foundry) and our [evaluation harness](https://github.com/Polygl0t/lm-evaluation-harness)
- Demo: [Tucano3-35B-A3B](https://huggingface.co/spaces/Polygl0t/Tucano3mendous)

**BibTeX**

```bibtex
@misc{correa2026tucano3mendous,
  title={{Tucano Trem3ndous: Even Better Open Source LLMs for Portuguese}},
  author={Corr{\^e}a, Nicholas Kluge and H{\"o}pfner, Anna and Sen, Aniket},
  journal={Hugging Face Blog},
  howpublished={\url{https://hf.co/blog/Polygl0t/tucano3}},
  year={2026}
}
```
