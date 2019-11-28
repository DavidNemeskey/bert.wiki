This page collects the various hyperparameter settings used to train BERT and derivative models.

| Model | Batch size | Seq. len. | Tokens/batch | Steps | Corpus size | Epochs | LR | Beta2 | Warmup | Misc |
|-------|-----------:|----------:|-------------:|------:|------------:|-------:|---:|------:|-------:|:-----|
| BERT  | 256 | 512 | 128k | 1M | 3.3G | 40 | 1e-4 | 0.999 | 10k | - |
| RoBERTa | 8k | 512 | 4M | 500k | 3.3G | 127 | 6e-4 | 0.98 | ? | Dynamic sampling, no NSP |
| RoBERTa Full | 8k | 512 | 4M | 500k | 33G | 63 | 4e-4 | 0.98 | ? | (LR: large model) |
| ALBERT | 4k | 512 | 2M | 125k | 3.3G | | Embedding size: 128, SOP task |
| CamemBERT | 8k | 512 | 4M | 100k | 16G? | 26?! | 7e-4 | 0.98 | 10k | French, Basically RoBERTa |
| HuBERT | 2k | 512 | 1M | 381,500 | 10G | 40 | 4e-4 | 0.98 | 10k | |