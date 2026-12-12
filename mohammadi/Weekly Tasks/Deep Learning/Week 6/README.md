# CNN Architectures: From LeNet to ResNet

A hands-on PyTorch study of how convolutional networks evolved. Each architecture is implemented, trained under a common protocol, and compared on
accuracy, parameter count, compute (MACs) and inference speed.

## Contents

| Part | Topic | What it covers |
|---|---|---|
| 1 | Convolution fundamentals + LeNet-5 | Output-size and parameter formulas, convolution from scratch (loops and im2col), LeNet-5 on MNIST |
| 2 | AlexNet | ReLU, dropout, overlapping pooling, LRN, augmentation; 62.4M-parameter ImageNet layout |
| 3 | Modular VGG | Config-driven VGG-11/13/16/19 builder, receptive-field calculator, stacked 3×3 vs single 7×7 |
| 4 | ResNet-18 | Residual blocks, projection shortcuts, skip-connection ablation, gradient-flow check |
| 5 | Benchmark | One training/evaluation protocol for all four models, comparison table and plots |
| 6 | Transfer learning | Pretrained ResNet-18 and VGG-16: scratch vs feature extraction vs partial vs full fine-tuning |

## Setup

- Python 3.10+, PyTorch >= 2.3, torchvision >= 0.18 (see `requirements.txt`).
- Developed and run on Google Colab with a GPU runtime.
- Run the notebook top to bottom. Parts 1–4 define the models, Part 5 benchmarks them, Part 6 is self-contained.
- CIFAR-10 and MNIST are downloaded automatically by torchvision. Pretrained weights are downloaded on first use.

## Architectures at a glance

| Model | Key idea | Variant trained | Params |
|---|---|---|---|
| LeNet-5 | Conv + pooling + FC, trained end to end | MNIST 28×28 (padding 2) / CIFAR-10 RGB 32×32 | 61,706 / 62,006 |
| AlexNet | ReLU, dropout, GPUs, depth | 10-class head (ImageNet layout: 62,378,344) | 58,322,314 |
| VGG-16 | Depth via stacked 3×3 convs | CIFAR variant, BatchNorm, hidden 512 (ImageNet layout: 138,357,544) | 15,253,578 |
| ResNet-18 | Residual connections | CIFAR stem (3×3, no max-pool) (ImageNet layout: 11,689,512) | 11,173,962 |

## Experimental protocol (Part 5)

- **Dataset:** CIFAR-10, split 45,000 train / 5,000 validation / 10,000 test (same split, fixed seed, for every model).
- **Model selection:** best epoch chosen on the validation set; the test set is evaluated once per model.
- **Training:** SGD, momentum 0.9, Nesterov, cosine schedule; learning rate per model (0.01 / 0.01 / 0.05 / 0.1); random-crop + horizontal-flip augmentation.
- **Speed:** median latency at batch size 1 and throughput at batch size 256, after warm-up and with GPU synchronization.
- **Complexity:** parameters and MACs (conv + linear layers) per image.
- **Input size:** 32×32 for LeNet-5, VGG-16-BN and ResNet-18; 64×64 for AlexNet (its stride-4 stem does not work at 32×32).

## Analysis

**Why each architecture appeared**
- **LeNet-5:** showed that learned convolutional features trained end to end beat hand-engineered ones on small images.
- **AlexNet:** scaled the idea up with ReLU, dropout and GPU training. Almost all of its parameters sit in the FC layers (about 58.6M of 62.4M in the ImageNet layout).
- **VGG:** replaced large filters with stacks of 3×3 convs. Three 3×3 layers cover the same 7×7 receptive field as one 7×7 layer with about 45% fewer parameters (110,592 vs 200,704 at C=64) and two extra nonlinearities. Its first FC layer alone holds about 103M parameters.
- **ResNet:** residual connections fix the degradation problem of very deep plain networks and give gradients a direct path. Global average pooling removes the large FC layers.