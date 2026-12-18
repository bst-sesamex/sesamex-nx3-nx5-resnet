# ResNet · `resnet18-cifar10-c1200`

Image classification · NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `resnet18-cifar10`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **1.167 ms** (rounds: 1.176, 1.167, 1.166 ms, 50 inferences per round) |
| Equivalent rate | **856.55 FPS** |
| Probe latency | 1.174 ms |
| NPU memory | 11.2 MiB (weights 10.7 MiB, internal 0.3 MiB, I/O 0.2 MiB) |
| Stability | 4192 inferences in 5.00 s, 0 failures |
| Model UID | `0x93192a04` |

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

Directory `model/c1200/resnet18-cifar10-c1200/`, compiled from [`conversion/configs/c1200/resnet18-cifar10-c1200/classify.yaml`](../../../conversion/configs/c1200/resnet18-cifar10-c1200/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet18.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet18.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet18.meta` | 1,539 | `fb46591352dcfb31341a196af674bcb1bfdf7141181ead16d685c5fbce8b0d10` |
| `resnet18.sdag.bin` | 6,912 | `69e501ffdd6b8859495509fe282764d064af74d2ab331b503a1c98b494e0008c` |
| `weights.bin` | 11,254,144 | `0eddf548b22c399afcb249bf04a9a0e4168f5e3beee5171f8be7ec76f347806d` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip c1200 resnet18-cifar10
sh tools/benchmark.sh resnet18-cifar10 --chip c1200
```
