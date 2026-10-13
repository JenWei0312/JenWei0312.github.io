---
layout: page
title: Writing
navigation: true
logo: 'assets/images/fairy.jpg'
current: technical_writing
permalink: /technical_writing/
show_layout_title: false
---

{% include section-header.html %}

Currently, my technical writing is primarily hosted on 🤗 [Hugging Face Hub](https://huggingface.co) and [Medium](https://medium.com). Below is a structured index of my research implementations, distributed systems debugging, and deep dives.

<br>

### 🚀 Featured Original Research

- `[Systems Engineering]` `[Debugging Post-Mortem]` [Scaling Orthogonal Optimizers in PyTorch FSDP (AI2 olmo-core PR #919)](https://github.com/allenai/OLMo-core/pull/919) — *An architectural breakdown and patch for integrating $O(n^3)$ orthogonal optimizers (Dion3/Muon) into a distributed FP8 training stack. The PR documentation serves as a deep dive into diagnosing a silent tensor-aliasing memory leak during Distributed Checkpoint (DCP) recovery and resolving API collisions between live CUDA tensors and static configuration dictionaries.*
- `[Original Research]` `[Post-Mortem]` [Hopper: The Optimizer That Learns Parallelism 2x Faster Than Adam](https://huggingface.co/blog/bird-of-paradise/training-rl-with-muon-3) — *A novel optimizer I developed from scratch specifically to handle the unique optimization landscapes of Reinforcement Learning. Includes a breakdown of its 2x training acceleration over Adam and post-mortem insights into its development.*
- `[Original Research]` `[Post-Mortem]` [Field Notes: Why Muon "Hollows Out" in RL (and What We Plan To DO Next)](https://huggingface.co/blog/bird-of-paradise/training-rl-with-muon-2) and [Field Notes: The Dilemma of Training Reasoning with Muon](https://huggingface.co/blog/bird-of-paradise/training-rl-with-muon-1)
- `[Ablation]` `[Post-Mortem]` [When Memory Meets Memory: Engram on Transformers vs GDN Hybrids](https://medium.com/when-memory-meets-memory-engram-on-transformers-vs-gdn-hybrids-6dbefa1b6d23) — *Integrating DeepSeek's Engram module into OLMo-core for a 2x2 architectural study. Includes a post-mortem on how a silent execution bug mimicked a false architectural gap.*

<br>

### ⚖️ Optimization & Numerical Stability

- `[Post-Mortem]` `[Investigation]` [The Three Horsemen of Numerical Divergence in Hybrid Models](https://huggingface.co) — *Unpacking why certain hybrid models experience catastrophic KL divergence spikes at Step 0 of GRPO training. Testing the MiniMax fix and establishing the practical boundary for precision requirements.*
- `[Deep Dive]` [Going Beyond AdamW: A Practical Guide to the Muon Optimizer](https://medium.com/when-safety-feels-like-gaslighting-my-experience-with-claude-166c8708e199)

<br>

### 🌐 Distributed Computing & Systems Engineering

- `[Deep Dive]` [The “Turtle Speed” Breakthrough 🐢✨, Part 3: My Map of the Distributed Nightmare](https://medium.com/the-turtle-speed-breakthrough-part-3-my-map-of-the-distributed-nightmare-b10ff4affd56)
- `[Deep Dive]` [The “Turtle Speed” Breakthrough 🐢✨ Part 2: The Blueprint for Distributed Chaos](https://medium.com/the-turtle-speed-breakthrough-part-2-the-blueprint-for-distributed-chaos-37fe343e7aa9)
- `[Deep Dive]` [The “Turtle Speed” Breakthrough 🐢✨: Decoding Distributed Optimizers from FSDP to Muon’s Secret Sauce](https://medium.com/the-turtle-speed-breakthrough-decoding-distributed-optimizers-from-fsdp-to-muons-secret-sauce-64fc76f20cd7)
- `[Glossary]` [No-BS Glossary: Distributed Training 🚀 + The WHY Behind The How](https://medium.com/no-bs-glossary-distributed-training-the-why-behind-the-how-6e5306e5acb4)
- `[Implementation]` [A Single Function, A World of Engineering: Deep Dive into Memory-Efficient Token Probability Calculation in Hugging Face TRL](https://medium.com/a-single-function-a-world-of-engineering-deep-dive-into-memory-efficient-token-probability-ea3a56dbd9fd)

<br>

### 🤖 Reinforcement Learning for Reasoning Tasks

- `[Implementation]` [Generate Once, Train Many: Implementing GRPO’s Efficient Sampling from Scratch](https://medium.com/generate-once-train-many-implementing-grpos-efficient-sampling-from-scratch-bab8bf7ad3ab)
- `[Deep Dive]` [Beyond `generate()`: A Deep Dive into Stateful, Multi-Turn LLM Rollouts for Tool Use](https://medium.com/beyond-generate-a-deep-dive-into-stateful-multi-turn-llm-rollouts-for-tool-use-336b00c99ac0)
- `[Deep Dive]` [The Evolution of Policy Optimization: Understanding GRPO, DAPO, and Dr. GRPO’s Theoretical Foundations](https://medium.com/the-evolution-of-policy-optimization-understanding-grpo-dapo-and-dr-3e758c54b2c6)
- `[Deep Dive]` [Bridging Theory and Practice: Understanding GRPO Implementation Details in Hugging Face’s TRL Library](https://medium.com/bridging-theory-and-practice-understanding-grpo-implementation-details-in-hugging-faces-trl-e2c8ae40b0f1)

<br>

### 🛡️ AI Ethics

- `[Perspective]` [When “Safety” Feels Like Gaslighting: My Experience With Claude](https://medium.com/when-safety-feels-like-gaslighting-my-experience-with-claude-166c8708e199)

<br>

### 📰 Research Feature Writing (DeepLearning.AI)
I regularly cover cutting-edge machine learning research breakthroughs for *The Batch*:

- `[Analysis]` [10 Million Tokens of Input Context](https://deeplearning.ai)
- `[Analysis]` [Better Spatial Perception for Robots](https://deeplearning.ai)

