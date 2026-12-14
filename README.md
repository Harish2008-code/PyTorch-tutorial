# PyTorch Tutorial

A hands-on series of 12 Jupyter notebooks that take you from tensor basics to Transformers in PyTorch. Each notebook is self-contained and builds on the ideas before it, so they are best read in order.

## Contents

| # | Notebook | Topics |
|---|----------|--------|
| 01 | [PyTorch Fundamentals](01%20Pytorch%20fundamentals.ipynb) | Tensors, matrix multiplication, reshape/view, broadcasting, autograd, device handling |
| 02 | [PyTorch Workflow](02%20Pytorch%20workflow.ipynb) | Datasets, training/testing loops, MAE/RMSE, saving and loading checkpoints |
| 03 | [Classification (ANN)](03%20PyTorch%20Classification%20%28ANN%29.ipynb) | Binary, multiclass and multilabel classification with feed-forward networks |
| 04 | [Computer Vision (CNN)](04%20pytorch%20computer%20vision%20%28CNN%29.ipynb) | Convolutional networks, image datasets, single-image inference |
| 05 | [Recurrent Neural Networks](05%20pytorch%20Recurrent%20Neural%20Networks%20RNN.ipynb) | Sequence modelling and time-series forecasting with RNNs |
| 06 | [LSTM](06%20PyTorch%20Long%20Short%20Term%20Memory%20Networks%20%28LSTM%29.ipynb) | Long Short-Term Memory networks for forecasting |
| 07 | [Autoencoders](07%20PyTorch%20Autoencoders.ipynb) | Image reconstruction with SSIM/MSE losses |
| 08 | [GRU](08%20PyTorch%20Gated%20Recurrent%20Unit%20%28GRU%29.ipynb) | Gated Recurrent Units for forecasting |
| 09 | [GAN](09%20PyTorch%20Generative%20Adversarial%20Network%20%28GAN%29.ipynb) | Generator/discriminator training with `BCEWithLogitsLoss` |
| 10 | [Graph Neural Networks](10%20PyTorch%20GNN.ipynb) | Node classification with PyTorch Geometric |
| 11 | [Transformer Encoder](11%20PyTorch%20Transformer%20Encoder.ipynb) | Self-attention and text classification |
| 12 | [Transformer Decoder](12%20PyTorch%20Transformer%20Decoder.ipynb) | Autoregressive text generation with temperature sampling |

## Getting started

```bash
git clone https://github.com/Harish2008-code/PyTorch-tutorial.git
cd PyTorch-tutorial

python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate

# 1. Install PyTorch + torchvision for your CPU/CUDA setup:
#    https://pytorch.org/get-started/locally/
# 2. Install the remaining dependencies:
pip install -r requirements.txt

jupyter lab
```

**Requirements:** Python 3.9+ and Jupyter (JupyterLab or VS Code). A GPU is optional but speeds up the longer training runs. Several notebooks download datasets or stock data (via `torchvision`, `datasets` and `yfinance`), so an internet connection is needed.

## Notes

- The RNN, LSTM and GRU notebooks forecast stock prices purely as a teaching exercise. They are **not** trading advice, and the models differ in size and training budget, so they are not a controlled benchmark.
- The time-series notebooks fit scalers on training data only and use a chronological train/validation/test split to avoid leakage.
- Some teaching demos monitor a held-out split during training. For real model selection, keep a separate validation set distinct from your final test set.

## Contributing

Issues and pull requests are welcome. If you spot an error or have a clearer explanation, please open one.

## License

Released under the [MIT License](LICENSE).
