## Step 6 — Dataset

For the HRM implementation, start with the **Sudoku-Extreme** task because it provides the clearest example of the complete data pipeline.

The data flow is:

```text
Raw Dataset
     ↓
Preprocessing
     ↓
Dataset
     ↓
DataLoader
     ↓
Input Batch
     ↓
HRM
     ↓
Prediction
     ↓
Loss
