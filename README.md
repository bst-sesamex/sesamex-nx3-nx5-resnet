English | [简体中文](./README_cn.md)

# ResNet

Supported platforms: **NX-3000-D008-M** and **NX-5000-D016-M**.

Image classification with ResNet-18 and ResNet-34: ImageNet-1k models (torchvision weights) and CIFAR-10 models. The models are compiled with BSTNNX 8.3.1 for both platforms. This repository provides the compiled packages, Python and C++ samples, conversion configs and test reports.

## Overview

- **Task**: Image classification
- **Paper**: https://arxiv.org/abs/1512.03385
- **Upstream**: [pytorch/vision](https://github.com/pytorch/vision)
- **Toolchain**: BSTNNX 8.3.1 (`8.3.1-de1720ad`)
- **Board runtime**: libbsnnrt 0.13.0
Training code is not part of this repository.

### Deployment notes

- Input: short side resized to 224, center crop 224x224, BGR planar uint8. The NPU input stage converts BGR to RGB and applies the ImageNet normalization, so the runtime does no color conversion.
- Output: 1000 INT8 logits; softmax and Top-K run on the CPU.
- `resnet18-cifar10` / `resnet34-cifar10`: CIFAR-10 image resized to 224x224, BGR planar uint8, 10 logits. The C++ sample is under `runtime/cpp_cifar10/` and the Python sample is `runtime/python/pybsnn_cifar10_demo.py`.

### Upstream pretrained weights

- PyTorch `torchvision` official weights: `resnet18` (https://download.pytorch.org/models/resnet18-f37072fd.pth), `resnet34` (https://download.pytorch.org/models/resnet34-b627a593.pth); legacy `classification` float ONNX provided by Black Sesame Technologies.

## Supported models

| Model | Task | Input | Parts | NX-3000-D008-M (FPS) | NX-5000-D016-M (FPS) |
|-|-|-|-:|-:|-:|
| `resnet18` | Image classification | 1x3x224x224 | 1 | [510.21](benchmarks/a1000/resnet18-a1000/classify.md) | [817.96](benchmarks/c1200/resnet18-c1200/classify.md) |
| `resnet18-cifar10` | Image classification | 1x3x224x224 | 1 | [526.83](benchmarks/a1000/resnet18-cifar10-a1000/classify.md) | [856.55](benchmarks/c1200/resnet18-cifar10-c1200/classify.md) |
| `resnet34` | Image classification | 1x3x224x224 | 1 | [311.15](benchmarks/a1000/resnet34-a1000/classify.md) | [520.59](benchmarks/c1200/resnet34-c1200/classify.md) |
| `resnet34-cifar10` | Image classification | 1x3x224x224 | 1 | [317.98](benchmarks/a1000/resnet34-cifar10-a1000/classify.md) | [534.13](benchmarks/c1200/resnet34-cifar10-c1200/classify.md) |

Each package runs with random inputs and batch size 1. After one warm-up, a monotonic clock on the board measures only `bsnn_run` and `bsnn_wait`. Input copies, explicit memory synchronization and CPU pre- and post-processing are excluded. Each of three rounds averages N calls. The reported latency is the median of the three round means. Equivalent FPS is 1000 divided by latency in milliseconds. Single-package rates use the unrounded latency. Split-model sums use the displayed millisecond values. Stability is measured separately. [Method](./evaluator/README.md)

## Accuracy

| Model | Dataset | Metric | FP32 (ONNX Runtime) | NX-3000-D008-M (INT8) | NX-5000-D016-M (INT8) |
|-|-|-|-:|-:|-:|
| `resnet18` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 64.0 / 82.0 | 64.0 / 81.0 | 64.0 / 81.0 |
| `resnet18-cifar10` | CIFAR-10 test (first 1000 images) | Top-1 (%) | 90.2 | 89.3 | 89.3 |
| `resnet34` | ImageNet-1k val (100 images) | Top-1 / Top-5 (%) | 64.0 / 86.0 | 65.0 / 84.0 | 65.0 / 84.0 |
| `resnet34-cifar10` | CIFAR-10 test (first 1000 images) | Top-1 (%) | 90.9 | 90.7 | 90.7 |

INT8 results are measured on the boards; the FP32 reference runs the float ONNX model in ONNX Runtime on the same images. Where the dataset column names a subset, the figures compare INT8 with FP32 and are not comparable with full-set results published upstream. Image lists and commands are in [evaluator/README.md](./evaluator/README.md).

## Model packages

| Platform | Model | Package directories (execution order) | Size | Config | Report |
|-|-|-|-:|-|-|
| NX-3000-D008-M | `resnet18` | `resnet18-a1000` | 11.2 MiB | [1](conversion/configs/a1000/resnet18-a1000/classify.yaml) | [1](benchmarks/a1000/resnet18-a1000/classify.md) |
| NX-5000-D016-M | `resnet18` | `resnet18-c1200` | 11.2 MiB | [1](conversion/configs/c1200/resnet18-c1200/classify.yaml) | [1](benchmarks/c1200/resnet18-c1200/classify.md) |
| NX-3000-D008-M | `resnet18-cifar10` | `resnet18-cifar10-a1000` | 10.7 MiB | [1](conversion/configs/a1000/resnet18-cifar10-a1000/classify.yaml) | [1](benchmarks/a1000/resnet18-cifar10-a1000/classify.md) |
| NX-5000-D016-M | `resnet18-cifar10` | `resnet18-cifar10-c1200` | 10.7 MiB | [1](conversion/configs/c1200/resnet18-cifar10-c1200/classify.yaml) | [1](benchmarks/c1200/resnet18-cifar10-c1200/classify.md) |
| NX-3000-D008-M | `resnet34` | `resnet34-a1000` | 20.9 MiB | [1](conversion/configs/a1000/resnet34-a1000/classify.yaml) | [1](benchmarks/a1000/resnet34-a1000/classify.md) |
| NX-5000-D016-M | `resnet34` | `resnet34-c1200` | 20.9 MiB | [1](conversion/configs/c1200/resnet34-c1200/classify.yaml) | [1](benchmarks/c1200/resnet34-c1200/classify.md) |
| NX-3000-D008-M | `resnet34-cifar10` | `resnet34-cifar10-a1000` | 20.4 MiB | [1](conversion/configs/a1000/resnet34-cifar10-a1000/classify.yaml) | [1](benchmarks/a1000/resnet34-cifar10-a1000/classify.md) |
| NX-5000-D016-M | `resnet34-cifar10` | `resnet34-cifar10-c1200` | 20.4 MiB | [1](conversion/configs/c1200/resnet34-cifar10-c1200/classify.yaml) | [1](benchmarks/c1200/resnet34-cifar10-c1200/classify.md) |

The model packages are stored in this repository under `model/<chip>/<package>/` and can be used on the board right after cloning. Run `sh tools/verify.sh --chip <chip> <model>` to check every file against the SHA256 in `manifest.yaml`.

## Layout

```text
.
├── README.md / README_cn.md
├── LICENSE                                   # MIT
├── manifest.yaml                             # model index and per-file SHA256
├── model/<chip>/<package>/                   # compiled model packages
├── conversion/                               # export scripts and compile configs
├── benchmarks/<chip>/<package>/<task>.md     # per-package test report
├── runtime/{common,cpp,cpp_cifar10,python}/  # Python and C++ samples, shared headers
├── evaluator/                                # benchmark and accuracy instructions
├── test_data/                                # sample inputs and reference outputs
├── tools/                                    # zoo.py, verify / run / benchmark scripts, bsnn_bench
```

## Quick start

Requirements on the board: libbsnnrt 0.13.0 with PyBSNN, Python 3 with numpy, opencv-python and PyYAML, and g++ / CMake for the C++ sample.

Check the board installation with `python3 -c "import pybsnn"`. To install PyBSNN, obtain a wheel matching the board image, Python ABI and libbsnnrt from the corresponding SDK release. Copy it to the board. The repository does not include a wheel.

```bash
read -r -p "PyBSNN wheel path: " PYBSNN_WHEEL
sh tools/install_pybsnn.sh "$PYBSNN_WHEEL"
```

```bash
# On the board, from the repository root (use --chip a1000 on NX-3000-D008-M)
python3 tools/zoo.py list
sh tools/verify.sh --chip c1200 resnet18
sh tools/run.sh resnet18 --chip c1200
sh tools/benchmark.sh resnet18 --chip c1200

# Python sample (PyBSNN)
(cd runtime/python && python3 pybsnn_cifar10_demo.py)
(cd runtime/python && python3 pybsnn_demo.py)

# C++ sample (native build on the board)
sh tools/build.sh
(cd runtime/cpp && bash run_demo.sh)
(cd runtime/cpp_cifar10 && bash run_demo.sh)
```

To compile the models yourself, see [conversion/README.md](./conversion/README.md).

## License

The code and documentation in this repository are licensed under the MIT License, see [LICENSE](./LICENSE).

The models are derived from the third-party projects and datasets below. Use and redistribution of the compiled models must also follow their licenses:

| Component | Source | License |
|-|-|-|
| ImageNet weights | [pytorch/vision (torchvision)](https://github.com/pytorch/vision) | BSD-3-Clause |
| CIFAR-10 weights | Black Sesame Technologies | MIT (this repository) |
| Training data | [ImageNet-1k (non-commercial research use); CIFAR-10](https://image-net.org/download) | Non-commercial research |
