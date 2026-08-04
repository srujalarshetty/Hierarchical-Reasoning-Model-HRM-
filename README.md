# Hierarchical Reasoning Model (HRM)

A personal deep dive into the **Hierarchical Reasoning Model (HRM)** paper.

This repository documents my journey of understanding, implementing, and experimenting with the ideas presented in the paper. The goal is not only to reproduce the architecture but also to understand the intuition behind every design choice.

---

## Objectives

- Read and understand the HRM paper from first principles.
- Explain each section in simple language.
- Implement the architecture from scratch.
- Reproduce key experiments where possible.
- Document insights, diagrams, and implementation notes.
- Explore possible improvements and future directions.

---

# Paper Overview

The Hierarchical Reasoning Model (HRM) proposes a recurrent neural architecture designed specifically for reasoning tasks.

Unlike modern Large Language Models that often rely on Chain-of-Thought reasoning, HRM performs reasoning directly in its latent representations through iterative computation.

The model is inspired by the hierarchical organization of the human brain, where different regions operate at different timescales.

---

# Core Idea

Instead of increasing model size or generating long reasoning traces, HRM increases **effective computational depth**.

The architecture contains two recurrent modules:

- **High-Level Module (H)** – responsible for slow, abstract planning.
- **Low-Level Module (L)** – responsible for fast, detailed computation.

The High-Level module guides the Low-Level module, while the Low-Level module repeatedly refines the solution before the High-Level module updates again.

---

# Architecture Overview

The model consists of four learnable components:

```
Input
   │
   ▼
Input Network (fI)
   │
   ▼
Embedded Representation
   │
   ▼
─────────────────────────────
High-Level Module (H)
        ▲
        │
Low-Level Module (L)
─────────────────────────────
   │
   ▼
Output Network (fO)
   │
   ▼
Prediction
```

---

## Components

### 1. Input Network (`fI`)

Converts the raw input into an internal representation (embedding) that is used throughout the computation.

---

### 2. Low-Level Module (`fL`)

The Low-Level module performs fast, detailed computations.

Responsibilities include:

- Local reasoning
- Search
- Refinement
- Intermediate computation

It updates **every timestep**.

---

### 3. High-Level Module (`fH`)

The High-Level module performs slower, abstract reasoning.

Responsibilities include:

- Planning
- Strategy
- Guiding the Low-Level module

It updates **only after several Low-Level updates**.

---

### 4. Output Network (`fO`)

The final prediction is generated from the High-Level hidden state after all computation cycles are completed.

---

# Computation Flow

The computation proceeds hierarchically.

```
Input
   │
   ▼
Input Embedding

Cycle 1

L
L
L
L

↓

H Update

Cycle 2

L
L
L
L

↓

H Update

...

Cycle N

↓

Output
```

Where:

- **T** = number of Low-Level computation steps per cycle.
- **N** = number of High-Level reasoning cycles.

Total computation depth:

```
N × T
```

---

# Why Two Modules?

Traditional recurrent models tend to converge to a single stable state, limiting further computation.

HRM instead alternates between:

1. Fast computation (Low-Level module)
2. Slow planning (High-Level module)

This creates a hierarchy of reasoning where planning and computation occur at different timescales.

---

# Current Understanding

From studying the architecture, my current understanding is:

- HRM focuses on increasing computation rather than model size.
- The Low-Level module performs iterative local computation.
- The High-Level module provides global guidance.
- Computation is hierarchical rather than purely sequential.
- The final prediction depends on the High-Level representation after multiple reasoning cycles.

---

# Next Steps

- Study Hierarchical Convergence
- Understand the One-Step Gradient Approximation
- Learn Deep Supervision
- Study Adaptive Computation Time (ACT)
- Implement the HRM architecture in PyTorch
- Reproduce experiments

---

# References

**Paper**

- *Hierarchical Reasoning Model (HRM)*

**Status**

🚧 Work in Progress

This repository is a learning project documenting my understanding and implementation of the Hierarchical Reasoning Model from the original research paper.
