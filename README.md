## Experimental Configuration and Hyperparameters

The hyperparameters used in the experiments are summarized below.

### 1. Model Architecture
- **Encoder layers:** 3
- **Decoder layers:** 3
- **Model dimension (`d_model`):** 256
- **Number of attention heads (`n_heads`):** 4
- **Dropout rate:** 0.30

### 2. Training Configuration
- **Batch size:** 16
- **Optimizer:** AdamW
- **Learning rate (`lr`):** `3e-4` (0.0003)

### 3. Learning Rate Scheduler
- **Scheduler:** Cosine Annealing Learning Rate (`CosineAnnealingLR`)
- **Maximum number of scheduler iterations (`T_max`):** 40
- **Minimum learning rate (`eta_min`):** `1e-6` (0.000001)
