# HRM Forward Pass

## Overview

The Hierarchical Reasoning Model (HRM) performs computation through **hierarchical recurrence** rather than a deep stack of layers.

Instead of many unique Transformer layers, HRM repeatedly executes **two recurrent modules** operating at different timescales:

- **Input Embedding Network** (`f_I`)
- **Low-Level Recurrent Module** (`f_L`)
- **High-Level Recurrent Module** (`f_H`)
- **Output Head** (`f_O`)

The overall computation can be summarized as:

```text
Input
  │
  ▼
Input Embedding
  │
  ▼
Initialize Hidden States
(zH, zL)
  │
  ▼
Repeat
(N cycles × T low-level steps)
  │
  ▼
Final High-Level State
  │
  ▼
Output Head
  │
  ▼
Prediction
  │
  ▼
Loss
```

---

# Forward Computation

## 1. Input Embedding

The raw input is first transformed into a latent representation.

\[
\tilde{x}=f_I(x)
\]

where

- \(x\) = input
- \(\tilde{x}\) = embedded representation

This embedding remains fixed throughout the recurrent computation.

---

## 2. Low-Level Update

At every low-level timestep,

\[
z_L^{i}=f_L
\left(
z_L^{i-1},
z_H^{i-1},
\tilde{x}
\right)
\]

The low-level module receives:

- previous low-level state
- current high-level state
- input embedding

Because it updates every timestep, it performs the fast iterative computation.

---

## 3. High-Level Update

The high-level module updates **only once every T low-level steps**.

\[
z_H^{i}
=
f_H
\left(
z_H^{i-1},
z_L
\right)
\]

Between updates,

\[
z_H^{i}=z_H^{i-1}
\]

Thus the high-level state evolves much more slowly than the low-level state.

---

## 4. Prediction

After all computation cycles,

\[
\hat{y}=f_O(z_H)
\]

Only the **final high-level state** is decoded.

The low-level state is **never decoded directly**.

---

# Complete Algorithm

```python
def forward(x):

    # -------------------------
    # Input embedding
    # -------------------------
    x_embed = input_embedding(x)

    # -------------------------
    # Initialize hidden states
    # -------------------------
    zH = init_high_state()
    zL = init_low_state()

    # -------------------------
    # Hierarchical recurrence
    # -------------------------
    for cycle in range(N):

        for t in range(T):

            # Fast computation
            zL = LowModule(
                zL,
                zH,
                x_embed
            )

        # Slow computation
        zH = HighModule(
            zH,
            zL
        )

    # -------------------------
    # Prediction
    # -------------------------
    y_hat = OutputHead(zH)

    return y_hat
```

---

# Computational Flow

```text
                 Input
                   │
                   ▼
          Input Embedding
                   │
                   ▼
      Initialize zH and zL
                   │
                   ▼
        ┌────────────────────┐
        │  Repeat N cycles   │
        │                    │
        │  Repeat T times    │
        │                    │
        │  zL = LowModule(   │
        │        zL, zH, x ) │
        │                    │
        │  zH = HighModule(  │
        │        zH, zL )    │
        └────────────────────┘
                   │
                   ▼
           OutputHead(zH)
                   │
                   ▼
              Prediction
                   │
                   ▼
                 Loss
```

---

# Training Loop (Deep Supervision)

During training, the paper wraps the forward computation inside another loop.

```python
state = initial_state

for segment in range(M):

    state, prediction = HRM(state, input)

    loss = CrossEntropy(prediction, target)

    backward()

    detach(state)
```

The hidden state is carried across segments but detached from the computation graph before processing the next segment.

---

# Key Takeaways

- HRM contains only **two recurrent modules**.
- The input embedding is computed once.
- The low-level module updates every timestep.
- The high-level module updates only after every **T** low-level steps.
- Prediction depends solely on the final high-level state.
- The hierarchy arises from recurrent computation across two different timescales rather than from stacking many layers.
