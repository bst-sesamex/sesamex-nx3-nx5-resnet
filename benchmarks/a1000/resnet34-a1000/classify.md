# ResNet · `resnet34-a1000`

Image classification · NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `resnet34`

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
| Latency (median) | **3.214 ms** (rounds: 3.217, 3.214, 3.211 ms, 50 inferences per round) |
| Equivalent rate | **311.15 FPS** |
| Probe latency | 3.225 ms |
| NPU memory | 21.7 MiB (weights 20.9 MiB, internal 0.6 MiB, I/O 0.2 MiB) |
| Stability | 1536 inferences in 5.00 s, 0 failures |
| Model UID | `0x6c8e5d31` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

### Previously reported accuracy

| Metric | Value |
|---|---|
| Accuracy (whole model, INT8) | Top-1 / Top-5 (%) 65.0 / 84.0 on ImageNet-1k val (100 images) |
| FP32 reference (ONNX Runtime, same images) | Top-1 / Top-5 (%) 64.0 / 86.0 |

## Inputs and outputs

| Tensor | Shape | Type | Format | Layout |
|-|-|-|-|-|
| input `images` | 1x3x224x224 | UINT8 | RGB888P | WHD |
| outputs | 1 tensor | | | |

## Package

Directory `model/a1000/resnet34-a1000/`, compiled from [`conversion/configs/a1000/resnet34-a1000/classify.yaml`](../../../conversion/configs/a1000/resnet34-a1000/classify.yaml).

| File | Size (bytes) | SHA256 |
|-|-:|-|
| `resnet34.ModelGraph.bin` | 56 | `bfad4020b9e4489129fac7775a1e6af2d8dad6419671103a7db2712247825c08` |
| `resnet34.ModelGraph.bin.txt` | 770 | `f9f55ecc3dc81ac44e66051fa8c3a246cb6d36961e4ed7f5a3b3e3d8443b4bd5` |
| `resnet34.meta` | 1,545 | `ed7d0cf98e1c1b6aba7f9427d8c19d830795b497eca0affe9737505ba67adc7a` |
| `resnet34.sdag.bin` | 10,240 | `af91b8ba208682045d03e43b9ad82cfc0087f8c7b922678c0f4917e64ec9dd08` |
| `weights.bin` | 21,912,640 | `ce4abad504cdd1be0645b8f66324eac1a6365a02577f611d52a353d1db05ee07` |

## Reproduce

On the board, from the repository root:

```bash
sh tools/verify.sh --chip a1000 resnet34
sh tools/benchmark.sh resnet34 --chip a1000
```
