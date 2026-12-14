# PyTorch learning notebooks — corrected edition

The original 12 notebooks have been edited in place in this **copy**, with three supplementary notebooks added. Run in filename order (01b after 01, 02b after 02, 09b before 10). The original uploads are untouched. The CNN notebook was renamed 03b to avoid duplicate ordering. Old outputs were cleared so they cannot be mistaken for corrected training results.

## Setup
Use Python 3 and JupyterLab or VS Code. Install compatible PyTorch and torchvision builds for your hardware from the official PyTorch installation instructions. Other dependencies are listed in requirements.txt. Several original notebooks require internet access for dataset downloads. GPU training is optional but useful for longer examples.

## Changes
- Fundamentals: correct matrix multiplication, CPU fallback, reshape/view, broadcasting, and autograd.
- Workflow: MAE/RMSE, inference mode and portable checkpoint loading.
- ANN: correct multilabel predictions and metrics, plotting correct model, preserve model device, GPU-safe inference.
- CNN: training mode and sample-weighted metrics, single-image inference.
- RNN/LSTM/GRU: train-only scaler fitting; chronological 70/10/20 target split; validation during training; test at end; common NVDA data and persistence baseline. LSTM optimizer recreated with model, RNN target aligned, GRU global RMSE. These are educational forecasts, not trading advice. The architectures have different model sizes and budgets; not a controlled benchmark.
- Autoencoder: combined SSIM/MSE labels and sample weighting.
- GAN: logits and BCEWithLogitsLoss; freeze discriminator parameters during generator update.
- GNN: validation monitoring and final test evaluation.
- Encoder: training-only vocabulary, validation split, weighted metrics, nonempty sequences.
- Decoder: input and temperature validation, restore training mode.
- New: autograd/backpropagation, datasets and training practices, scaled dot-product attention.

## Verification and limits
All notebooks were checked with nbformat and Jupyter-aware Python syntax parsing. CPU smoke tests were run for the three new notebooks, fundamentals, recurrent model loops using synthetic prices (one epoch), and decoder prompt validation/generation. Full original training runs, GPU tests, external dataset downloads and performance comparisons were not performed. Workflow, ANN, CNN and autoencoder still monitor a held-out split in their original teaching demos; for model selection use the separate validation pattern in 02b. Advanced topics such as diffusion, deployment, transfer learning and reinforcement learning remain future extensions, rather than being represented as completed notebooks.
