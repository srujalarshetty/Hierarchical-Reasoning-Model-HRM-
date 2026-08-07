# Hierarchical Reasoning Model (HRM) – Training Configuration

This document summarizes the **training setup** described in the HRM paper (**Hierarchical Reasoning Model**, arXiv:2506.21734v3). It intentionally excludes implementation-specific hyperparameters that are only available in the released code.

---

# Training Summary

| Component | Configuration |
|-----------|---------------|
| **Loss** | Sequence-to-sequence Cross Entropy. When Adaptive Computation Time (ACT) is enabled, the total loss is **Cross Entropy + Binary Cross Entropy (Q-head)**. |
| **Teacher Forcing** | **Yes.** HRM is trained using supervised sequence-to-sequence learning from input/output pairs. |
| **Recursion Depth** | Parameterized by **N** (high-level cycles) and **T** (low-level recurrent steps). Effective reasoning depth is **N × T**. Exact values are implementation-specific. |
| **Deep Supervision** | Yes. Loss is computed after every reasoning segment, and hidden states are detached before the next segment. |
| **Gradient Approximation** | One-step gradient approximation (no Backpropagation Through Time). Memory complexity is **O(1)**. |
| **Batch Size** | Not specified in the paper. |
| **Learning Rate Scheduler** | Constant learning rate with **linear warm-up**. |
| **Optimizer** | **Adam-atan2** (scale-invariant Adam variant). |
| **Epochs** | Not specified in the paper. |

---

# Loss Function

Without ACT:

```text
Loss = Sequence Cross Entropy
```

With ACT:

```text
Loss = Sequence Cross Entropy
     + Binary Cross Entropy(Q-head)
```

The Q-head learns whether to:

- Continue reasoning
- Halt reasoning

using Q-learning targets.

---

# Teacher Forcing

HRM is trained using standard supervised sequence-to-sequence learning.

During training:

- Input sequence → HRM
- Output sequence compared with ground truth
- Cross entropy computed over all output tokens

Unlike Chain-of-Thought models, HRM **does not require intermediate reasoning labels**.

---

# Deep Supervision

Instead of computing loss only once, HRM applies supervision after every reasoning segment.

For each segment:

1. Forward pass
2. Compute prediction
3. Compute loss
4. Update parameters
5. Detach hidden state
6. Continue reasoning

This provides:

- Stable optimization
- Faster convergence
- More frequent gradient signals
- No long-range BPTT

---

# Gradient Computation

HRM avoids Backpropagation Through Time (BPTT).

Instead it uses a **one-step gradient approximation** inspired by Deep Equilibrium Models (DEQ).

Benefits:

- O(1) memory
- No hidden-state history
- Better GPU utilization
- Simpler autograd implementation

---

# Recursive Reasoning

HRM reasoning consists of:

```
Segment
 ├── N high-level cycles
 │
 └── Each cycle
      ├── T low-level recurrent updates
      └── 1 high-level update
```

Effective computational depth:

```
Depth = N × T
```

The paper intentionally leaves the exact values of **N** and **T** as implementation hyperparameters.

---

# Adaptive Computation Time (ACT)

During training, HRM decides whether to:

- Halt
- Continue

using a learned Q-head.

Training objective:

```
Cross Entropy
+
Binary Cross Entropy(Q-values)
```

This allows the model to allocate more computation only when necessary.

---

# Optimizer

The paper trains HRM using:

```
Adam-atan2
```

Properties:

- Scale-invariant Adam variant
- Constant learning rate
- Linear warm-up

The paper discusses AdamW when explaining theoretical stability of ACT, but **Adam-atan2** is the optimizer used for training.

---

# Learning Rate

```
Scheduler:
    Constant LR
    +
    Linear Warm-up
```

No cosine decay, exponential decay, or step scheduler is described.

---

# Batch Size

The paper does **not** specify:

- Batch size
- Gradient accumulation
- Number of workers

These are implementation details.

---

# Epochs

The paper does **not** report:

- Number of epochs
- Maximum training iterations
- Early stopping criteria

These values are expected to be found in the released implementation.

---

# Summary

| Hyperparameter | Value |
|----------------|-------|
| Loss | Cross Entropy (+ BCE for ACT) |
| Teacher Forcing | ✅ Yes |
| Deep Supervision | ✅ Yes |
| Gradient | One-step approximation |
| BPTT | ❌ No |
| Memory Complexity | O(1) |
| Recursion Depth | N × T (implementation-specific) |
| Batch Size | Not specified |
| Scheduler | Constant LR + Linear Warm-up |
| Optimizer | Adam-atan2 |
| Epochs | Not specified |

---

## Reference

**Hierarchical Reasoning Model (HRM)**  
Guan Wang et al.  
arXiv:2506.21734v3 (2025)
