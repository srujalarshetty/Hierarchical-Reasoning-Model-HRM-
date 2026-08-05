# HRM Hidden State Analysis

## Overview

The Hierarchical Reasoning Model (HRM) maintains exactly **two recurrent hidden states** throughout computation.

| Hidden State | Owner |
|--------------|-------|
| `zL` | Low-Level Module |
| `zH` | High-Level Module |

No additional recurrent memory is defined.

---

# Hidden States

## Low-Level State (`zL`)

The low-level hidden state represents the fast computational process.

Conceptually, it stores:

- local reasoning
- detailed computation
- search process
- iterative refinements
- temporary working memory

It changes at every low-level timestep.

---

## High-Level State (`zH`)

The high-level hidden state stores a more abstract representation.

Conceptually, it captures:

- long-term reasoning
- global planning
- abstract strategy
- accumulated computation across cycles

It evolves much more slowly than the low-level state.

---

# State Ownership

Each recurrent module owns and updates its own hidden state.

| Module | Updates |
|---------|----------|
| Low-Level Module | `zL` |
| High-Level Module | `zH` |

No other component directly writes to these states.

---

# Update Schedule

## Low-Level State

Updated every timestep.

```text
L  L  L  L  L  L ...
```

Equation

\[
z_L
\leftarrow
f_L
(z_L,z_H,\tilde{x})
\]

---

## High-Level State

Updated only after every **T** low-level updates.

```text
LLLL H
LLLL H
LLLL H
```

Equation

\[
z_H
\leftarrow
f_H
(z_H,z_L)
\]

This slower update frequency creates two distinct computational timescales.

---

# Information Flow

The two states communicate asymmetrically.

## Low-Level Module

Receives

- previous low-level state
- current high-level state
- input embedding

```text
zL(previous)
      │
      │
zH(current)
      │
      ▼
 Low Module
      │
      ▼
 Updated zL
```

---

## High-Level Module

Receives

- previous high-level state
- final low-level state after T iterations

```text
Updated zL
      │
      ▼
 High Module
      │
      ▼
 Updated zH
```

---

# Interaction Between States

The computation alternates between fast and slow updates.

```text
High State
     │
     ▼

Low Module
     │
     ▼

Updated Low State
     │
     ▼

High Module
     │
     ▼

Updated High State
```

The high-level state guides the low-level computation, while the low-level state provides new information back to the high-level module.

---

# Hierarchical Convergence

The paper argues that this interaction enables **hierarchical convergence**.

A conventional recurrent network typically converges toward a single equilibrium:

```text
Hidden State
     ↓
Update
     ↓
Update
     ↓
Converges
```

Once converged, further computation produces little change.

HRM instead alternates between two hidden states:

```text
High State
     │
     ▼

Low State converges

↓

High State updates

↓

Low State converges again

↓

High State updates

↓

Repeat
```

Each update of the high-level state changes the context for the low-level module, shifting its equilibrium and allowing computation to continue instead of stagnating.

---

# Why Two Hidden States?

The architecture separates reasoning into two complementary processes:

| Low-Level State | High-Level State |
|-----------------|------------------|
| Fast updates | Slow updates |
| Local computation | Global reasoning |
| Fine-grained search | Long-term planning |
| Working memory | Abstract memory |

This hierarchy allows HRM to perform iterative reasoning across multiple levels of abstraction.

---

# Summary

The hidden-state mechanism is the central innovation of HRM.

- Exactly **two recurrent hidden states** are maintained.
- Each module owns and updates its own state.
- The low-level state performs fast, detailed computation.
- The high-level state integrates information more slowly.
- Alternating updates create **hierarchical convergence**, enabling continued reasoning across multiple computation cycles.
