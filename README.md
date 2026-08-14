# AlexNet on CIFAR-10

This notebook implements an AlexNet-style convolutional neural network in PyTorch and trains it on [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html), a dataset of 60,000 labelled 32 × 32 colour images across ten classes.

![CIFAR-10 classes](cifar10_classes.jpg)

## Result

The saved notebook run reaches **82.05% test accuracy** after ten epochs. The recorded run used a CUDA GPU and completed training in approximately 33 minutes.

| Setting | Value |
| --- | --- |
| Optimizer | Adam |
| Learning rate | `3e-4` |
| Loss | Cross entropy |
| Batch size | 64 |
| Epochs | 10 |
| Input resize | 256 × 256 |

The result is the output stored in [`cifar10_alexnet.ipynb`](cifar10_alexnet.ipynb); it has not been independently rerun as part of the documentation update.

## Run the notebook

The original package versions were not recorded. [`environment.yml`](environment.yml) provides a reconstructed 2020-era compatibility environment for rerunning the historical notebook.

```bash
conda env create -f environment.yml
conda activate alexnet-cifar10
jupyter lab cifar10_alexnet.ipynb
```

Run the cells from top to bottom. CIFAR-10 downloads automatically into `./data`. Training automatically uses CUDA when it is available and otherwise falls back to CPU; CPU training will take considerably longer.

## Architecture

The implementation follows the broad AlexNet pattern: five convolutional layers followed by a two-layer classifier, with ReLU activations, max pooling, and dropout. The final layer produces logits for the ten CIFAR-10 classes.

![AlexNet architecture](alex.png)

## Reproducibility notes

- Hardware and library versions can affect runtime and final accuracy.
- The compatibility environment is reconstructed rather than an export from the original training machine.
- The notebook contains its original outputs so the reported result can be inspected without retraining.
- For a fresh benchmark, record the random seed, hardware, package lock, and per-class metrics alongside the new run.

## References

- [ImageNet Classification with Deep Convolutional Neural Networks](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf)
- [CIFAR-10 dataset](https://www.cs.toronto.edu/~kriz/cifar.html)

## License

Licensed under the [MIT License](LICENSE).
