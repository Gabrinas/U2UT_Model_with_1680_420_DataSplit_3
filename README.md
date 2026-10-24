Hyperparameters of the experiment carried out here are as follows: 

Encoder Layers: 3
Decoder Layers: 3
d_model: 256
n_heads: 4
dropout: 0.30
batch_size: 16
AdamW:
    lr = 3e-4
    weight_decay = 1e-4
Scheduler:
    CosineAnnealingLR
    T_max = 40
    eta_min = 1e-6
