# AI workshop — resources to keep exploring

Companion reading list for the AI workshop. A curated list of the best places to go
deeper, whether you want to *see* how these systems work, read a clear explanation, or
build one yourself. Tags mark who each item is aimed at, but most are worth a look
regardless of background.

`[start here]` accessible to everyone · `[intermediate]` some technical comfort helps ·
`[for engineers]` code / math · `[reference]` look it up when you have a question

**Contents**

- [See it work — interactive visualizations](#see-it-work--interactive-visualizations)
- [The clearest explainers — watch and read](#the-clearest-explainers--watch-and-read)
- [Build one yourself — Andrej Karpathy's hands-on track](#build-one-yourself--andrej-karpathys-hands-on-track)
- [Hugging Face — the open ecosystem](#hugging-face--the-open-ecosystem)
- [Prompting — getting more out of the models](#prompting--getting-more-out-of-the-models)
- [Going deeper — interpretability, agents, and the source material](#going-deeper--interpretability-agents-and-the-source-material)
- [Try a base model yourself](#try-a-base-model-yourself)

---

## See it work — interactive visualizations

These run in your browser. The first one is the close cousin of the self-playing
animation you saw in the talk.

- **LLM Visualization** — https://bbycroft.net/llm `[start here]`
  A 3D walkthrough of a real GPT-style model running a single token of inference, down
  to every add and multiply. Best on desktop. This is the "see the whole machine at once" tool.

- **Transformer Explainer** — https://poloclub.github.io/transformer-explainer/ `[start here]`
  A live GPT-2 running in your browser. Type text, watch attention and next-token
  probabilities update in real time, and drag the temperature slider. (Georgia Tech.)

- **CNN Explainer** — https://poloclub.github.io/cnn-explainer/ `[start here]`
  The 2D convolution story from the talk, made interactive: watch filters slide over an
  image and light up on edges, then stack into higher-level detectors.

- **Neural Network Playground** — https://playground.tensorflow.org `[start here]`
  This *is* the "simple parts sum into any curve" slide, hands-on. Add neurons and layers
  and watch a network learn to separate data. Great for building intuition about training.

- **Embedding Projector** — https://projector.tensorflow.org `[intermediate]`
  The RAG idea made visual: words and concepts as points in space, with similar meaning
  sitting close together. Spin the 3D cloud and search for nearest neighbors.

- **Diffusion Explainer** — https://poloclub.github.io/diffusion-explainer/ `[intermediate]`
  Bonus, for the image-generation side: how a text prompt becomes a picture, step by step.

---

## The clearest explainers — watch and read

- **3Blue1Brown — Deep Learning series** — https://www.3blue1brown.com/topics/neural-networks `[start here → intermediate]`
  The gold standard for visual intuition. The most relevant chapters:
  - Ch 5 — *But what is a GPT?* (transformers, embeddings, overall structure)
  - Ch 6 — *Attention, visually explained*
  - Ch 7 — *How might LLMs store facts*
  - Plus a short 9-minute *Large Language Models explained briefly* for the impatient.

- **Financial Times — "Generative AI exists because of the transformer"** — https://ig.ft.com/generative-ai/ `[start here]`
  A scroll-through visual essay. The single best link to send a non-technical colleague.

- **The Illustrated Transformer** (Jay Alammar) — https://jalammar.github.io/illustrated-transformer/ `[intermediate]`
  The canonical annotated diagram-by-diagram breakdown of the architecture. A modern classic.

- **Karpathy — "Deep Dive into LLMs like ChatGPT"** — https://www.youtube.com/watch?v=7xTGNNLPyMI `[start here]`
  3.5 hours, general audience, no math required. The full training stack — pretraining,
  fine-tuning, RLHF, hallucination, "thinking" models — with the mental models to match.
  If you only watch one long thing, this is it.

- **Karpathy — "Intro to Large Language Models"** — https://www.youtube.com/watch?v=zjkBMFhNj_g `[start here]`
  The one-hour version of the above, from his busy-person talk. A great overview.

---

## Build one yourself — Andrej Karpathy's hands-on track

For the engineers who want to write the code, not just watch it.

- **Neural Networks: Zero to Hero** — https://karpathy.ai/zero-to-hero.html `[for engineers]`
  A full video course building up from a single neuron to a GPT, in code. Start here.
  - *micrograd* — a tiny autograd engine; backpropagation from scratch (this is literally
    the forward-pass / backprop / weight-update loop from the animation, in ~100 lines).
  - *makemore* — build a character-level language model step by step.
  - *"Let's build GPT: from scratch, in code, spelled out"* — the capstone video.

- **nanoGPT** — https://github.com/karpathy/nanoGPT `[for engineers]`
  Minimal, readable GPT training/inference. The reference small codebase.

- **nanochat** — https://github.com/karpathy/nanochat `[for engineers]`
  New (Oct 2025). A full end-to-end ChatGPT clone — tokenizer, pretraining, fine-tuning,
  RLHF, web UI — trainable for ~$100. The whole system fits in one context window.

- **"The Unreasonable Effectiveness of Recurrent Neural Networks"** — https://karpathy.github.io/2015/05/21/rnn-effectiveness/ `[intermediate]`
  The 2015 blog post that made a lot of people fall in love with this stuff. Still a great read.

---

## Hugging Face — the open ecosystem

- **The Hub** — https://huggingface.co `[reference]`
  Where the open models, datasets, and demos live. Browse, download, or run models.

- **The LLM Course** — https://huggingface.co/learn/llm-course `[intermediate → for engineers]`
  Free, thorough, hands-on with the `transformers` library. The best structured on-ramp
  to actually working with models.

- **Spaces** — https://huggingface.co/spaces `[start here]`
  Thousands of live, no-install demos. Good for trying a model in your browser.

- **Note on leaderboards:** Hugging Face's **Open LLM Leaderboard was retired in March 2025**
  (benchmarks were getting gamed and outgrown). For a current "which model is best" view,
  use **LMArena / Chatbot Arena** — https://lmarena.ai — where models are ranked by
  blind human head-to-head votes.

---

## Prompting — getting more out of the models

- **Anthropic — Prompt engineering overview** — https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview `[start here]`
  Clear, practical, with a prompt library of worked examples.

- **Prompt Engineering Guide (DAIR.ai)** — https://www.promptingguide.ai `[intermediate → reference]`
  The most comprehensive open guide — techniques, papers, and patterns (few-shot,
  chain-of-thought, ReAct, and more). Good to bookmark.

- **Learn Prompting** — https://learnprompting.org `[start here]`
  A gentle, well-structured course that assumes no background.

- **OpenAI — Prompt engineering guide** — https://platform.openai.com/docs/guides/prompt-engineering `[reference]`
  Vendor-specific but the principles transfer.

---

## Going deeper — interpretability, agents, and the source material

- **Anthropic — "Mapping the Mind of a Large Language Model"** — https://www.anthropic.com/research/mapping-mind-language-model `[intermediate]`
  Finding millions of human-interpretable "features" inside a real model — and steering
  behavior by turning them up ("Golden Gate Claude"). This is the honest, evidence-based
  version of the manifold / steering theme from the talk.

- **Anthropic — "Building effective agents"** — https://www.anthropic.com/engineering/building-effective-agents `[for engineers]`
  The clearest practical writeup of agent patterns — maps directly onto the orchestrator +
  specialists design you saw in the demo.

- **"Attention Is All You Need"** (Vaswani et al., 2017) — https://arxiv.org/abs/1706.03762 `[for engineers]`
  The 11-page paper that started all of this. Worth reading once.

- **Distill.pub** — https://distill.pub `[intermediate]`
  Archived but a treasure trove of beautifully visual ML explainers.

- **Ollama** — https://ollama.com `[for engineers]`
  Run models locally, offline — the same approach as the demo. `ollama run llama3.1`
  and you have a model on your own machine.

---

## Try a base model yourself

To feel the difference between a raw next-token predictor and a fine-tuned assistant —
the "before and after" of the training-phases slide:

- **GPT-2 in the browser** — https://huggingface.co/openai-community/gpt2 `[start here]`
  Use the inference widget. A pure base model: it continues text, it doesn't answer you.

- **Together AI Playground** — https://api.together.ai/playground `[intermediate]`
  Run base and instruction-tuned models side by side (free tier, account needed).

---

*Everything above is free unless noted. Links current as of the workshop date; a couple of
the fast-moving ones (leaderboards, Karpathy's latest videos) are worth a quick re-check.*
