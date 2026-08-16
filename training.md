## Step 5 — Training

This section separates the **training mechanism** of HRM from the **training hyperparameters** defined by the implementation.

### Training Overview

```text
Input
  │
  ▼
HRM Recurrence
  │
  ├── Low-level computation
  ├── High-level computation
  ├── Low-level computation
  └── ...
  │
  ▼
Prediction
  │
  ▼
Cross-Entropy Loss
  │
  ▼
Backward Pass
  │
  ▼
Detach Recurrent State
  │
  ▼
Next Training Segment
