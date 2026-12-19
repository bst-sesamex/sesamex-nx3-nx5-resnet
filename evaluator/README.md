English | [简体中文](./README_cn.md)

# ResNet evaluation

This document describes how the performance and accuracy figures of this repository are produced.

## Prerequisites

- Board: NX-3000-D008-M or NX-5000-D016-M with libbsnnrt 0.13.0 and PyBSNN.
- Model packages under `model/<chip>/` checked with `sh tools/verify.sh --chip <chip>`.
- For accuracy: Python 3 with numpy and opencv-python on the board; onnxruntime (FP32 reference) on a host PC.

## NPU inference benchmark

2026-12-18 · libbsnnrt 0.13.0 · firmware master-v8.0.0 · automatic engine selection.

| Board | System | Kernel | bstnpu driver |
|---|---|---|---|
| NX-3000-D008-M | 2.1.0_20261117-001338_371859 | 5.10.59+2.0.0-rt52 | 0.1.5 |
| NX-5000-D016-M | V2.1.1_20261210-224245_391612 | 6.1.64-rt17 | 0.2.3 |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds.

An independent two-call probe sets N to 50 below 15 ms, 20 from 15 to under 80 ms, 8 from 80 to under 300 ms, or 3 at 300 ms and above. Single-package rates use unrounded latency. Split estimates add the reported millisecond values. A separate stability test runs for at least five seconds and counts calls by completion status. Numbered links lead to the reports. Timing does not verify accuracy.

| Model | Packages | NX-3000-D008-M (ms / FPS) | NX-5000-D016-M (ms / FPS) |
|---|---:|---:|---:|
| `resnet18` | 1 | 1.960 / 510.21 ([1](../benchmarks/a1000/resnet18-a1000/classify.md)) | 1.223 / 817.96 ([1](../benchmarks/c1200/resnet18-c1200/classify.md)) |
| `resnet18-cifar10` | 1 | 1.898 / 526.83 ([1](../benchmarks/a1000/resnet18-cifar10-a1000/classify.md)) | 1.167 / 856.55 ([1](../benchmarks/c1200/resnet18-cifar10-c1200/classify.md)) |
| `resnet34` | 1 | 3.214 / 311.15 ([1](../benchmarks/a1000/resnet34-a1000/classify.md)) | 1.921 / 520.59 ([1](../benchmarks/c1200/resnet34-c1200/classify.md)) |
| `resnet34-cifar10` | 1 | 3.145 / 317.98 ([1](../benchmarks/a1000/resnet34-cifar10-a1000/classify.md)) | 1.872 / 534.13 ([1](../benchmarks/c1200/resnet34-cifar10-c1200/classify.md)) |

### Reproduce on the board

Install g++ with C++17 support and the libbsnnrt and libbsrpc development files on the board. Start Bash at the repository root and select the target platform.

```bash
CHIP=c1200  # NX-5000-D016-M: c1200, NX-3000-D008-M: a1000
sh tools/bench/build.sh
sh tools/verify.sh --chip "$CHIP" resnet18
sh tools/benchmark.sh resnet18 --chip "$CHIP"
```

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `resnet18` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 64.0 / 82.0 | 64.0 / 81.0 | 64.0 / 81.0 |
| `resnet18-cifar10` | CIFAR-10 test (first 1000 images) | Top-1 (%) | 90.2 | 89.3 | 89.3 |
| `resnet34` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 64.0 / 86.0 | 65.0 / 84.0 | 65.0 / 84.0 |
| `resnet34-cifar10` | CIFAR-10 test (first 1000 images) | Top-1 (%) | 90.9 | 90.7 | 90.7 |

### Datasets

- ImageNet-1k: the 100 validation images listed in [imagenet_val100.txt](./imagenet_val100.txt) (file name and class index). Put them in one directory and keep the synset prefix of the file names.
- CIFAR-10: the first 1000 images of the test batch, resized to 224x224 as in `runtime/python`.

Datasets are not included in this repository; obtain them from their official sources under their licenses.

### Usage

```bash
read -r -p "IMAGES directory: " IMAGES
python3 evaluator/eval_cls_imagenet.py --backend pybsnn --model model/c1200/resnet18-c1200 --images "$IMAGES" --classes runtime/common/imagenet_classes.txt --offset 0 --limit 0
```

Run this FP32 example on the host from the repository root using the same data.

```bash
read -r -p "IMAGES directory: " IMAGES
python3 evaluator/eval_cls_imagenet.py --backend onnx --model conversion/assets/resnet18/resnet18.onnx --images "$IMAGES" --classes runtime/common/imagenet_classes.txt --offset 0 --limit 0
```

## Files

- [`eval_cls_imagenet.py`](./eval_cls_imagenet.py): ImageNet Top-1/Top-5 accuracy for the ResNet (ImageNet) models (board INT8 or float ONNX on a PC).
