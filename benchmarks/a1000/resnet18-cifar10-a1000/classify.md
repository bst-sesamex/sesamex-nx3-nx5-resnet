# ResNet · `resnet18-cifar10-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `resnet18-cifar10`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **1.898 ms** (rounds: 1.899, 1.897, 1.898 ms, 50 inferences per round) |
| Equivalent rate | **526.83 FPS** |
| Probe latency | 1.899 ms |
| NPU memory | 11.2 MiB (weights 10.7 MiB, internal 0.3 MiB, I/O 0.2 MiB) |
| Stability | 2569 inferences in 5.00 s, 0 failures |
| Model UID | `0xb0dfa369` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 (%) 89.3 on CIFAR-10 test (first 1000 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 (%) 90.2 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `input` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/resnet18-cifar10-a1000/`, compiled from [`conversion/configs/a1000/resnet18-cifar10-a1000/classify.yaml`](../../../conversion/configs/a1000/resnet18-cifar10-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet18.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet18.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet18.meta` | 1,541 | `af83c3a7c796bff85f44bdbfbf95fb9d6e7e6fb7a6c1ffa896a0718decc33ddd` |
| `resnet18.sdag.bin` | 6,912 | `23dcf7ec2b7c690b36c9bf3a9f34f96ca7eb35583293ffd78278882c5dd53146` |
| `weights.bin` | 11,253,952 | `88b3c628363e527c046b5d2eb68b96b865156c484f5bc78bb37a419c477e5c4a` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 resnet18-cifar10
sh tools/benchmark.sh resnet18-cifar10 --chip a1000
```
